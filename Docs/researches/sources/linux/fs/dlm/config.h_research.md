# Research: sources/linux/fs/dlm/config.h

## Purpose
Declares DLM configuration data structures, constants, exported defaults, and configfs query functions used by the DLM subsystem.

## Important APIs/Data Structures
Defines `DLM_MAX_SOCKET_BUFSIZE`, `DLM_MAX_ADDR_COUNT`, `DLM_PROTO_TCP`, and `DLM_PROTO_SCTP`. `struct dlm_config_node` represents membership records returned to lockspace code, including node ID, weight, gone/new flags, comm sequence, and release-recover value. `struct dlm_config_info` stores global cluster settings such as TCP port, buffer size, table sizing, timers, logging, protocol, mark, recover callbacks, and cluster name.

Declares `dlm_rhash_rsb_params`, global `dlm_config`, and functions `dlm_config_init`, `dlm_config_exit`, `dlm_config_nodes`, `dlm_comm_seq`, `dlm_our_nodeid`, and `dlm_our_addr`.

## Control Flow
The header has no runtime control flow; it defines the contract consumed by DLM initialization, lockspace membership, communication setup, and resource table code.

## Dependencies
Depends on DLM lockspace/resource name constants, socket address storage type, rhashtable parameter type, endian integer types, and boolean/integer kernel types.

## Integration Points
`config.c` implements the declarations. Other DLM modules read `dlm_config`, request configured members, query communication sequence numbers, and discover local node identity/address data.

## Risks
Changing structure layout or defaults affects configfs ABI consumers and DLM membership/recovery behavior. Protocol and address count constants must stay aligned with lowcomms/midcomms expectations.

## Test/Build Signals
Compile-time signal is successful inclusion by DLM config, communications, and lockspace code. Runtime signal is consistent interpretation of `dlm_config_node` arrays returned by `dlm_config_nodes`.
