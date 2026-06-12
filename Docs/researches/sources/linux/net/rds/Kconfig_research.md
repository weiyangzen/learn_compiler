# Research: sources/linux/net/rds/Kconfig

## Purpose
Defines configuration options for Reliable Datagram Sockets core support, RDMA/Infiniband transport, TCP transport, debug logging, and GCOV profiling.

## Important APIs/Data Structures
- `CONFIG_RDS` enables the AF_RDS core and depends on `INET`.
- `CONFIG_RDS_RDMA` enables RDS over Infiniband and depends on RDS, Infiniband, and address translation.
- `CONFIG_RDS_TCP` enables RDS over TCP and depends on RDS plus the IPv6 tautology used to make it visible with either IPv6 setting.
- `CONFIG_RDS_DEBUG` enables debug messages.
- `CONFIG_GCOV_PROFILE_RDS` enables coverage profiling for RDS code.

## Control Flow
Kconfig exposes the core protocol as a tristate. RDMA and TCP transport options are separate tristates that can be built alongside or independently as modules. Debug and GCOV options affect compilation behavior rather than runtime selection.

## Dependencies
Depends on INET networking, optional Infiniband/RDMA CM support, optional TCP/IP support from the core network stack, and Kbuild rules in `sources/linux/net/rds/Makefile`.

## Integration Points
The selected symbols control whether `rds.o`, `rds_rdma.o`, and `rds_tcp.o` are built. The transport choices determine which `struct rds_transport` implementations can be registered at runtime.

## Risks
RDS sockets need at least one transport module loaded for useful remote communication. RDS/IB is more restrictive than the symbol dependency suggests because code also checks initial network namespace and IB device capabilities.

## Test/Build Signals
Build signals include core-only, TCP-only, RDMA-only, both transports, debug flag compilation with `-DRDS_DEBUG`, and GCOV profile builds. Runtime signals include AF_RDS socket creation with no transport loaded and successful transport registration when modules load.
