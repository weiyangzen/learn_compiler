# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/crdump.c

## Purpose
Collects and controls protected configuration-register dumps for mlx5 crash diagnostics through PCI VSC access.

## Important APIs/Data Structures
- `mlx5_crdump_enable()` / `mlx5_crdump_disable()` toggle protected CR scan access.
- `mlx5_crdump_collect()` gathers the dump into caller-provided `u32` storage.
- `mlx5_crdump_fill()` reads DWORDs from CR space and substitutes `BAD_ACCESS` on read failure.

## Control Flow
Enable checks capability and current enablement, then opens protected CR access. Collection validates capability and enabled state, scans `dev->priv.crdump_size` worth of CR space through `mlx5_vsc_gw_read_block_fast()`, and falls back per DWORD on failed reads. Disable closes the VSC gateway when enabled.

## Dependencies
Depends on mlx5 core device state, `lib/pci_vsc.h`, PCI VSC gateway helpers, and debug capability bits.

## Integration Points
Used by crash-dump or health paths that need raw CR-space state from the device.

## Risks
Protected CR access is hardware-sensitive; enable/disable imbalance can leave access open or unavailable. Partial read failures intentionally preserve dump shape with `BAD_ACCESS`, which consumers must distinguish from real register content.

## Test/Build Signals
Build requires PCI VSC helpers. Runtime signals are successful enable/collect/disable flows on capable hardware and `-EOPNOTSUPP` on unsupported devices.
