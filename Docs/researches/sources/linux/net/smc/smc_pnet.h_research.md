# Research: sources/linux/net/smc/smc_pnet.h

## Purpose

`smc_pnet.h` declares the SMC PNET table interface and the small per-network-namespace data structures used to associate physical network IDs with SMC network devices, RoCE devices, and ISM devices.

## Important APIs and Data Structures

- `struct smc_pnettable` contains the mutex and list head for user configured PNET table entries.
- `struct smc_pnetids_ndev` and `struct smc_pnetids_ndev_entry` track PNET IDs currently represented by UP network devices, with refcounts for duplicate devices sharing a PNET ID.
- `smc_pnetid_by_dev_port()` wraps architecture/platform PNET ID lookup and returns `-ENOENT` when `CONFIG_HAVE_PNETID` is unavailable.
- Declared lifecycle APIs include `smc_pnet_init()`, `smc_pnet_exit()`, `smc_pnet_net_init()`, and `smc_pnet_net_exit()`.
- Declared lookup APIs include `smc_pnet_find_roce_resource()`, `smc_pnet_find_ism_resource()`, `smc_pnet_find_alt_roce()`, `smc_pnetid_by_table_ib()`, and `smc_pnetid_by_table_smcd()`.

## Control Flow

The header itself has no executable control flow beyond the conditional inline wrapper for hardware PNET ID lookup. When platform PNET IDs are supported, `smc_pnetid_by_dev_port()` delegates to `pnet_id_by_dev_port()`. Otherwise it makes PNET hardware lookup fail predictably so callers can fall back to user table mappings or direct device matching.

## Dependencies

The header depends on `net/smc.h` for SMC constants such as `SMC_MAX_PNETID_LEN`, optional `<asm/pnet.h>` for platform PNET ID discovery, and forward declarations for SMC IB, ISM, init, and link-group types.

## Integration Points

`smc_net` embeds the declared table/list structures for each namespace. SMC connection setup, device registration, link failover, and netlink administration include this header to access PNET lookup and lifecycle operations.

## Risks

The conditional inline wrapper defines system-wide fallback behavior when hardware PNET IDs are unavailable. Callers must treat nonzero return values as "not found" rather than fatal in paths that can use user table mappings. The per-net structures expose locking expectations that must match `smc_pnet.c`: table mutations under a mutex and active PNET ID list changes under an rwlock.

## Test and Build Signals

Build signals include clean compilation with and without `CONFIG_HAVE_PNETID`. Runtime signals are indirect: PNET table netns initialization succeeds, device PNET ID lookup falls back cleanly on unsupported platforms, and SMC-R/SMC-D setup can still use configured table entries.
