# Research: sources/linux/net/rds/Makefile

## Purpose
Defines the RDS core and transport object composition for Kbuild. It maps Kconfig choices to the AF_RDS core module, RDMA transport module, and TCP transport module.

## Important APIs/Data Structures
- `obj-$(CONFIG_RDS) += rds.o` builds the core RDS object.
- `rds-y` includes socket, bind, congestion, connection, info, message, recv/send, stats, sysctl, thread, transport, loop, page, and RDMA core helpers.
- `obj-$(CONFIG_RDS_RDMA) += rds_rdma.o` builds the Infiniband transport object.
- `rds_rdma-y` includes RDMA transport, IB connection, receive/send/ring/stats/sysctl/RDMA/FRMR code.
- `obj-$(CONFIG_RDS_TCP) += rds_tcp.o` builds the TCP transport object.

## Control Flow
Kbuild combines the listed source files into composite module or built-in objects based on selected symbols. Debug builds add `-DRDS_DEBUG`, and GCOV builds set `GCOV_PROFILE := y`.

## Dependencies
Depends on the RDS Kconfig symbols and on cross-object symbols declared mainly in `rds.h`, `ib.h`, TCP headers, and RDMA transport headers.

## Integration Points
This file establishes module boundaries: core APIs and registration live in `rds.o`, while `rds_rdma.o` and `rds_tcp.o` register transport implementations with the core. It also shows that the listed research files are only part of larger RDS core/IB modules.

## Risks
Transport files rely on many core symbols, so changing object membership can create unresolved references. Debug and GCOV flags apply to the whole directory build context for selected objects and can affect timing-sensitive code size/performance.

## Test/Build Signals
Build signals include successful `rds.o`, `rds_rdma.o`, and `rds_tcp.o` linkage, modular unload/load ordering, debug builds emitting `RDS_DEBUG` paths, and GCOV profile object generation when requested.
