# Research: sources/linux/net/smc/smc_netns.h

## Purpose

`smc_netns.h` defines the per-network-namespace private SMC data container. It connects SMC network namespace state to pnet table management.

## Important APIs/data structures

- `extern unsigned int smc_net_id` identifies the registered per-net namespace storage slot.
- `struct smc_net` contains `struct smc_pnettable pnettable` and `struct smc_pnetids_ndev pnetids_ndev`.

## Control flow

This header has no executable control flow. Per-net initialization code outside this listed set allocates or retrieves `struct smc_net` using `smc_net_id`, then pnet code uses the embedded tables for namespace-specific device mapping.

## Dependencies

The header includes `smc_pnet.h` for pnet table and netdevice pnetid structures.

## Integration points

- Used by SMC pnet management and namespace registration code outside this file set.
- Indirectly affects files in this set because `smc_ib.c`, `smc_ism.c`, and `smc_core.c` rely on pnetids to select devices and group links.

## Risks

- Incorrect `smc_net_id` registration or teardown would make namespace-private pnet state unavailable or stale.
- Pnet table state is namespace-scoped; code must avoid accidentally using init-net assumptions for SMC-R/SMC-D device matching.

## Test/build signals

- Build should validate `smc_pnet.h` definitions are available.
- Runtime namespace tests should create pnet mappings in separate network namespaces and verify SMC device/link selection does not bleed across namespaces.
