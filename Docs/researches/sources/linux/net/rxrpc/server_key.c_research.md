# Research: sources/linux/net/rxrpc/server_key.c

## Purpose
This file defines RxRPC server key handling and server-socket keyring configuration. It validates and prepares `rxrpc_s` keys and exposes helpers for kernel services to attach server security keyrings and manage response handling.

## Important APIs/Data Structures
- `key_type_rxrpc_s` registers the `"rxrpc_s"` key type.
- `rxrpc_vet_description_s()` validates descriptions of the form `serviceId:securityIndex[:security-specific]`.
- `rxrpc_preparse_s()`, `rxrpc_free_preparse_s()`, `rxrpc_destroy_s()`, and `rxrpc_describe_s()` delegate security-specific key operations through `struct rxrpc_security`.
- `rxrpc_server_keyring()` binds a named keyring to a userspace server socket.
- `rxrpc_sock_set_security_keyring()` and `rxrpc_sock_set_manage_response()` are exported kernel service helpers.

## Control Flow
Key creation first vets the description, then `rxrpc_preparse_s()` extracts service/security IDs, looks up the security class, stores it in the preparsed payload, and invokes the class-specific server-key preparser. Cleanup and description operations similarly call optional security callbacks. Socket keyring setup rejects duplicate keyrings and invalid option lengths, resolves a keyring by name, and stores it on `rx->securities`. Kernel helper setup is serialized with `lock_sock()`.

## Dependencies
The implementation depends on the Linux keyring subsystem, RxRPC security-class lookup, key-type/user-key headers, socket locking, and `struct rxrpc_sock` state.

## Integration Points
The key type is consumed by RxRPC server authentication paths. `rxrpc_server_keyring()` is the userspace socket option path, while exported helpers support in-kernel RxRPC services that configure sockets before binding/listening.

## Risks
Description parsing is intentionally strict; malformed service or security indexes fail early. Keyring attachment is single-shot and must occur before kernel sockets leave `RXRPC_UNBOUND`. Security callback absence yields `-EINVAL`, so adding a security class requires matching server-key methods.

## Test/Build Signals
Build requires AF_RXRPC and keyring support. Useful signals are key instantiation failures, socket option errors, and security callback behavior for each registered RxRPC security class.
