# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_intr.c

## Purpose
This file implements generic vNIC interrupt-control resource allocation and programming.

## Important APIs/Data Structures
- `vnic_intr_alloc()` and `vnic_intr_alloc_with_type()` bind an interrupt control MMIO resource.
- `vnic_intr_init()` programs coalescing timer/type, mask-on-assertion, and clears credits.
- `vnic_intr_coalescing_timer_set()` converts microseconds to hardware cycles through `vnic_dev` conversion state.
- `vnic_intr_clean()` resets interrupt credits.

## Control Flow
Allocation obtains the indexed interrupt resource from the vNIC resource table. Initialization writes coalescing and masking controls. Cleanup clears credits but does not free DMA memory because interrupt resources are MMIO windows owned by the device.

## Dependencies
Depends on `vnic_dev_get_res()`, interrupt timer conversion in `vnic_dev.c`, `vnic_intr.h` register layout, and ENIC logging helpers.

## Integration Points
Called by ENIC resource allocation and initialization to configure per-vector interrupt controls for INTx/MSI/MSI-X modes.

## Risks
Incorrect timer conversion or mask-on-assertion programming can cause interrupt storms or lost interrupts. Missing resources return `-EINVAL` and must be handled by allocation unwind.

## Test/Build Signals
Compile coverage from ENIC resources. Runtime signs include stable interrupt delivery, expected coalescing behavior, and no failed INTR resource logs.
