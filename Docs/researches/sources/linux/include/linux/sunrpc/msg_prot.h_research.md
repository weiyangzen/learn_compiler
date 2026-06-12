# Research: sources/linux/include/linux/sunrpc/msg_prot.h

## Purpose
Defines core ONC RPC protocol constants: version, auth flavors, message/reply status enums, record marking, header sizes, and rpcbind netid/universal-address limits.

## Important APIs/data structures
`rpc_authflavor_t`, `enum rpc_auth_flavors`, `rpc_msg_type`, `rpc_reply_stat`, `rpc_accept_stat`, `rpc_reject_stat`, `rpc_auth_stat`, `rpc_fraghdr`, RPC header size macros, and `RPCBIND_*` netid/address constants are central.

## Control flow
No runtime code exists. Encoders and decoders consume these constants to build RPC call/reply headers, stream record fragments, auth verifiers, and rpcbind universal addresses.

## Dependencies
Depends on integer types and inet address length constants via `linux/inet.h`.

## Integration points
Used by XDR encoders, client/server RPC dispatch, authentication, rpcbind registration, socket/RDMA transports, and address conversion helpers.

## Risks
Protocol constants are wire ABI; changing values or size limits breaks interoperability. `RPC_DROP_REPLY` is internal and should not be sent as a normal accept status.

## Test/build signals
RPC interop tests, rpcbind registration/getport, TCP record fragmentation handling, auth failure decoding, and compile checks around header size calculations are relevant signals.
