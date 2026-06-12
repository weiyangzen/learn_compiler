# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_phc.h

## Purpose
`ena_phc.h` declares the ENA PTP hardware clock state structure and PHC lifecycle/query APIs shared by ENA netdev, ethtool, devlink, and PHC implementation code.

## Important APIs/data structures
`struct ena_phc_info` contains the kernel `ptp_clock_info`, registered `ptp_clock`, back pointer to `struct ena_adapter`, a spinlock protecting PHC reads, and an `enabled` flag controlled by the kernel/devlink path.

The declared API covers enable state, active state, PHC index lookup, initialization/destruction of device PHC support, and allocation/freeing of the private PHC state.

## Control flow
There is no direct control flow in the header. The intended lifecycle is allocate with `ena_phc_alloc()`, enable/disable with `ena_phc_enable()`, initialize during ENA device init with `ena_phc_init()`, query with `ena_phc_get_index()`, destroy with `ena_phc_destroy()`, and free with `ena_phc_free()`.

## Dependencies
The header depends on `<linux/ptp_clock_kernel.h>` and a forward-visible `struct ena_adapter` from including ENA code.

## Integration points
`ena_netdev.h` stores `struct ena_phc_info *` in `struct ena_adapter`. `ena_phc.c` implements this header. `ena_ethtool.c` calls `ena_phc_get_index()` for timestamp capabilities, and `ena_netdev.c` ties allocation/init/destroy/free to PCI device lifecycle.

## Risks
The enabled flag and active clock pointer have different meanings; callers must not treat an enabled-but-unregistered PHC as usable. The adapter back pointer is filled during registration, so timestamp callbacks depend on initialization order. Missing PTP dependency handling would break builds or leave ethtool timestamp reporting inconsistent.

## Test/build signals
Build signal is successful inclusion by ENA source files with PTP clock declarations available. Runtime signal is consistent PHC state transitions: disabled devices report index `-1`, supported and enabled devices register a PTP clock, and remove/reset paths do not use freed `ena_phc_info`.
