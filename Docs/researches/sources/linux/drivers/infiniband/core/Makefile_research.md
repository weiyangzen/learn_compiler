# Research: sources/linux/drivers/infiniband/core/Makefile

## Purpose
This Makefile builds the RDMA/InfiniBand core objects, connection managers, userspace interfaces, MAD support, memory-registration support, and optional policy integrations.

## Important APIs/Data Structures
- `ib_core.o` includes core objects such as verbs, device, cache, netlink, address resolution, SA query, MAD, restrack, counters, lag, and iter helpers.
- `ib_cm.o`, `iw_cm.o`, `rdma_cm.o`, and `rdma_ucm.o` build connection-management paths.
- `ib_umad.o` builds userspace MAD support.
- `ib_uverbs.o` aggregates uverbs command, ioctl, type, and UAPI support objects.
- Conditional additions include security, RDMA cgroup, user memory, DMA-buf memory, ODP, and CMA configfs.

## Control Flow
There is no runtime control flow. Kbuild composes multi-object modules from `*-y` lists according to InfiniBand Kconfig symbols. `CFLAGS_cma_trace.o += -I$(src)` adds a local include path for trace generation.

## Dependencies
The file depends on symbols from `drivers/infiniband/Kconfig`, including `INFINIBAND`, `INFINIBAND_ADDR_TRANS`, `INFINIBAND_USER_MAD`, `INFINIBAND_USER_ACCESS`, `INFINIBAND_USER_MEM`, `INFINIBAND_ON_DEMAND_PAGING`, `SECURITY_INFINIBAND`, and `CGROUP_RDMA`.

## Integration Points
This is the central build composition point for RDMA core. It connects the top-level directory build to exported core APIs used by provider drivers and upper-layer protocols. `addr.o` is included in `ib_core-y`, so RDMA address resolution is always present with the core.

## Risks
Conditional object lists must remain consistent with symbol dependencies and exported APIs. Moving a source file between `ib_core`, `rdma_cm`, or `ib_uverbs` can create module dependency or symbol visibility regressions. Trace include flags are easy to lose during refactors.

## Test/Build Signals
Build permutations should include core only, RDMA CM enabled, userspace MAD, uverbs, user memory, ODP, cgroup, and security. Link failures usually identify missing conditional objects or misplaced exports.
