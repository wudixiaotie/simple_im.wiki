
### Offline message
Type: LIST  
Key: <<"offline_", UserId/binary>>  
Value: [<<"offline_", UserIdBin/binary, "_", MsgId>>, ..]  

Type: STRING  
Key: <<"offline_", UserIdBin/binary, "_", MsgId>>  
Value: MsgBin  
### Relationship between client and node
Type: HASH  
Key: <<"client_", Token/binary>>  
Value: [<<"ip">>, Ip,<<"port">>, Port, <<"user_id">>, UserId]