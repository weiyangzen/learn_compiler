# Research: sources/linux/net/smc/smc_ib.h

## Purpose

`smc_ib.h` declares the SMC-R RDMA device abstraction and the internal APIs used to manage RoCE ports, queue pairs, protection domains, memory regions, DMA mapping, GID selection, and SMC-R device netlink dumping.

## Important APIs/data structures

- `struct smc_ib_devices` is the global protected list of SMC-visible IB devices.
- `struct smc_ib_device` wraps an `ib_device` with per-port attributes, MACs, pnetids, event handling, CQs, tasklets, link counters, going-away bits, and netdev ifindexes.
- `SMC_MAX_PORTS`, `SMC_GID_SIZE`, and `SMC_IB_MAX_SEND_SGE` define local RoCE limits used by core and WR code.
- Inline helpers `smc_ib_gid_to_ipv4()` and `smc_ib_net()` convert GIDs and retrieve the RDMA net namespace.
- Function declarations expose client registration, port activity, queue-pair setup, memory-region handling, DMA sync, GID determination, route lookup, and netlink dump support.

## Control flow

The header defines the API boundary rather than implementing workflows. `smc_core.c` uses these declarations during link creation and buffer mapping. Device registration code in `smc_ib.c` owns the global list and populates the fields declared here. Inline helpers support SMCv2 route/GID decisions and link-group net namespace assignment.

## Dependencies

The header includes interrupt, Ethernet, mutex, wait, RDMA verbs, and `<net/smc.h>` declarations. It forward-declares core types to avoid requiring all users to include full core internals first.

## Integration points

- Used by `smc_core.h` and `smc_core.c` to define and manipulate links.
- Implemented by `smc_ib.c`.
- Used by netlink and pnet-related code to expose and match SMC-R devices.
- The declared `smc_lgr_list` extern connects device error handling to active SMC-R link groups.

## Risks

- `SMC_MAX_PORTS` is fixed at two, so higher-port devices are intentionally truncated in SMC discovery.
- `smc_ib_net()` returns NULL if device pointers are missing; callers must handle that before dereferencing.
- `smc_ib_gid_to_ipv4()` treats IPv4-mapped and zero-prefix GIDs specially, which is important for SMCv2 route selection.

## Test/build signals

- Header consumers should compile cleanly with RDMA verbs enabled.
- Unit or static tests can validate that `struct smc_ib_device` fields match use in netlink, event, and core code.
- Runtime tests should validate that net namespace, GID conversion, and port counters are consistent across link creation and removal.
