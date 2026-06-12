# Research: sources/linux/net/smc/smc_core.h

## Purpose

`smc_core.h` defines the core runtime model for SMC connections, SMC-R links, SMC-R/SMC-D link groups, buffer descriptors, remote tokens, and connection initialization data. It is the primary shared contract between the core transport implementation and the IB, ISM, LLC, CLC, netlink, and socket layers.

## Important APIs/data structures

- `struct smc_lgr_list` stores a protected list of link groups and a monotonically incremented group number.
- `enum smc_lgr_role`, `enum smc_link_state`, `enum smc_lgr_type`, `enum smcr_buf_type`, and `enum smc_llc_flowtype` encode role, link status, redundancy state, SMC-R buffer strategy, and LLC flow state.
- `struct smc_link` models one RoCE link, including IB device/port, PD/QP, WR send/receive resources, GIDs, peer QP data, link ids, refcount, state, and LLC testlink state.
- `struct smc_buf_desc` describes reusable send buffers and receive buffers. Its union splits SMC-R scatterlist/MR state from SMC-D DMB token, SBA index, DMA address, and attach state.
- `struct smc_link_group` is the central grouping object. It owns connection rbtrees, buffer lists, workqueues, refcounting, SMC version metadata, and either SMC-R link/rtoken/LLC state or SMC-D peer GID/device state.
- `struct smc_init_info` carries negotiated setup data into link-group and connection creation.
- Inline helpers include `smc_lgr_find_conn()`, `smc_conn_lgr_valid()`, `smc_link_usable()`, `smc_link_sendable()`, `smc_link_active()`, `smc_gid_be16_convert()`, and `smc_set_pci_values()`.

## Control flow

The header does not implement major workflows, but it encodes the invariants those workflows depend on. Connections are found by alert token in an rbtree through `smc_lgr_find_conn()`. Link usability is separated from sendability: activating links can be usable for receive-side setup while only RTS queue pairs are sendable. Link groups carry both common state and transport-specific state, so users must branch on `lgr->is_smcd` before accessing the SMC-R or SMC-D union members.

## Dependencies

The header includes Linux atomic/types/SMC/Pci headers, RDMA verbs, generic netlink, `net/smc.h`, `smc.h`, `smc_ib.h`, and `smc_clc.h`. It forward-declares SMC socket, CLC accept/confirm, SMCD device, and CLC local message types to limit include coupling.

## Integration points

- Implemented primarily by `smc_core.c`.
- Consumed by `smc_ib.c` for link and device state, `smc_llc.c` for link-group LLC fields, `smc_ism.c` for SMC-D link groups and buffers, `smc_diag.c` and `smc_netlink.c` for diagnostics, and socket/CLC code outside this file set.
- The prototypes expose the stable internal API for link lifecycle, buffer creation, rtoken exchange, link switching, and netlink dumps.

## Risks

- The large union in `struct smc_link_group` makes incorrect `is_smcd` checks dangerous because unrelated fields overlap.
- `struct smc_link` holds multiple related arrays that must share the same WR index; allocation or cleanup code must keep them synchronized.
- Buffer descriptor flags (`is_map_ib`, `is_reg_mr`, `is_conf_rkey`, `is_dma_need_sync`, `is_reg_err`, `is_vm`) are compact but interdependent, increasing cleanup risk.
- `smc_set_pci_values()` has architecture-specific s390 behavior under `CONFIG_S390`.

## Test/build signals

- Compile with and without IPv6 is not directly affected here, but RDMA and SMC-D configuration coverage is important because this header exposes both.
- Static checking should flag invalid union access or missing declarations quickly because many C files include this header.
- Runtime validation should confirm link group dumps, diagnostic GID formatting, link failover, and SMC-D buffer handling use consistent ids and state transitions.
