#	Giới thiệu
Đây là chương trình training dành cho các bạn Fresher và Associated Software Enginer JAVA, nhằm giúp các bạn nắm được những công nghệ trong team và cách ứng dụng thực tế vào dự án.
#	Công cụ cần thiết  
**1. JDK 1.8.xxx**  
**2. Netbean 8.2**  
**3. Maven 3.xxx**  
**4. Mysql 5.6.xxx**  
**5. Redis Cache 3.0.7**  
**6. ActiveMQ 5.14.0**  
**7. Zookeper 3.4.8**  
**8. Kafka 2.1**

# Nội dung đề bài
* Có một khách sạn kinh doanh nhỏ, hoạt động cho thuê phòng, tính tiền khách hàng, và cần xem một vài thông tin báo cáo biểu mẫu  

## Thực thể và các mối quan hệ như sau  
**1. Room**  

	FieldName	  	| DataType	|Required|Description
	------------	|---------	|-------|----------
	 roomID	  	|	String	  	|Y	|PK
	 roomName		|	String		|Y	| Tên Phòng
	 roomType		|	int			|Y|1: single, 2: double, 3: three, 4: tập thể
	 createDate	| 	DateTime	| Y| default system date  
	 isActive		|	boolean	| Y|default true  
	 description	|	String		| N|default empty  
	 
**2. Menu**  
		 
	 FieldName	| DataType	| Required|Description
	------------	|---------	|---------|-----------
	priceID		|	String		| Y|PK
	roomID			|	String		| Y|	
	amount			|	long		| Y|Tiền Phòng
	isActive		| 	boolean	|Y|
	createDate	|	DateTime	| Y|default system date 
	note			| String 		|N| Ghi Chú  
**3. Customer**  

	 FieldName	| DataType	| Required|Description
	------------	|---------	|---------|-----------  
	customerID	|	String		| Y	|PK
	fullName		|	String		| Y|	
	address		| String		|Y	|	
	dayOfBirth	| DateTime	| Y|	
	phoneNumber	|	String	| Y| Số phone
	createDate   |DateTime|Y	|
	
**4. Booking**  

	FieldName	| DataType	| Required|Description
	------------	|---------	|---------|-----------  
	bookingID	|	String		| Y	|PK
	customerID	|	String		| Y	|
	roomID			|	String		| Y|	
	bookingDate	| DateTime	| Y|	
	fromDate		|	DateTime	| Y| ngày nhận phòng
	toDate			|   DateTime	| Y| ngày trả phòng
	bookingStatus|	int			|Y	|1: active, 2: đã trả  
	
**5. CheckOut**  

	 FieldName	| DataType	| Required|Description
	------------	|---------	|---------|-----------  
	bookingID		|	String		|Y| PK
	roomID			| String		|Y| PK
	totalAmount	| long			|Y|	Số tiền phải trả
	checkOutDate	| DateTime	|Y| Ngày trả phòng  
	
**6. Charging**
	
	FieldName	| DataType	| Required|Description
	------------	|---------	|---------|-----------  
	chargeID		|String	|Y	|	PK
	bookingID	|	String		| Y	|
	totalAmount	|	long		| Y	|
	chargeDate	|DateTime		| Y|
	tpeTransID	| long		|	Y| transid TPE trả về khi thanh toán
	tpeReturnCode|int	|Y	| ReturnCode do TPE trả về
	chargeStatus|int		|	Y	|1: thành công, -1: exception, -2: failed  

	  
#    Here We Go
###  Phần 1:  
Viết API thêm xoá sửa Phòng , Đơn Giá, Khách Hàng, Đặt Phòng, Trả Phòng  
 	**Yêu cầu:**  
 	 + API viết dưới dạng restAPI, servlet. API nhận post json body và response json data  
 	 + Storage : mysql  
 	 + Maven   
 	**Gợi ý:**  
         - Project Name : hotel-api  
 	 - Chia thành 4 layer : DTO, DataAccess, Bussiness, Handler  
 	 - Dùng java lib cơ bản : servlet-api-3.0, mysql-connector-java-5.1.25, Jetty-8.1.13.v20130916, c3p0-0.9.1.2,commons-pool2-2.4.2, ...  
 	 - Maven, JDK, Netbean, Mysql.  
 	 - Host API với embeded jetty.  
 	 - Viết unit test 
 	 
	
###  Phần 2:
Viết phần GUI WebSite cho phép nhập Phòng, Đơn Giá, Khách Hàng, Đặt Phòng, Tính Tiền	.  
Login sử dụng google authen service của cty.    
Cho phép thêm xoá sửa user login vào ứng dụng.  
 	**Yêu cầu:**    
 	- GUI viết bằng happax, httml + bootstrap + css  
 	**Gợi ý:**  
 	- Project Name : hotel-website  
 	- Dùng java lib cơ bản : servlet api, bootstrap, Jetty-8.1.13.v20130916, httpclient, httpcore, ...  
 	- Maven, JDK, Netbean  
 	- Host GUI Website với embeded jetty.    
###  phần 3 : 
Update API của phần 1 lên gRPC  
	**Yêu cầu:**  
	 - Update API của phần 1 lên dùng gRPC  
	 - Update GUI để call API viết trên fw gRPC  
	**Gợi ý:**  
 	 - Download https://github.com/grpc/grpc-java  
 	 - Download protobuf 3.1.x  
 	 
###  phần 4 :  
+ Update lên ko dùng Mysql nữa mà dùng redis Cache(Single Node) để lưu thông tin Phòng, Đơn Giá, Khách Hàng, Đặt Phòng.
	   (phải dùng locking khi insert, update , delete phòng, đơn giá,  đặt phòng)   
	   
###  phần 5 : 
+ Gen tự động chuỗi  bookingID theo format ( yyyymmddxxxxxxxxx) dùng mô hình producer, consumer để pool sẵng range  ID.  

###  phần 6 :  
+ Thanh Toán tiền phòng qua zalopay app ( hình thức QRCode)
+ Dùng zookeper(distributed cordinator) làm transaction tính tiền ( bookingID) 
	   ( có tiến trình check transtatus  thông qua activeMQ delay interval )  
	    
###  phần 7 : 
+ Bắn log đặt phòng, checkout, tính tiền về hệ thống dùng kafka và save xuống log file dùng log4j( format mỗi dòng là chuỗi json )   

###  phần 8 : 
+ Ghi log của phần 7 xuống cassandra  	

###  phần 9 : 
+ Show chart phòng nào đang được đặt và đang trống
+ Show chart loại phòng được đặt trong tháng
+ Show chart tổng danh số của khách sạn theo từng tuần / tháng  



  
	
	
	
	
	

	

	
	
	

 



 