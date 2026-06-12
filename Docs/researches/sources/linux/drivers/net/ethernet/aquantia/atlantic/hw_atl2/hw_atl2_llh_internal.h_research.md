# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh_internal.h

## Purpose
This internal header is the ATL2 register-field map used by the low-level hardware helpers. It defines MMIO addresses, masks, shifts, widths, defaults, and address-generating macros for ATL2 RPF, RSS, VLAN, queue/TC mapping, TX scheduling, launch-time, action resolver, shared-buffer, boot, and MCP interrupt registers.

## Important APIs/Data Structures
There are no functions or structs. Important macro families include `HW_ATL2_RPF_*` for RPF and action resolver control, `HW_ATL2_RX_Q_TC_MAP_*` and `HW_ATL2_TX_Q_TC_MAP_*` for queue-to-TC mapping, `HW_ATL2_TPS_DATA_*` for TX scheduler weights/credits, `HW_ATL2_LT_CTRL_*` for launch-time control, `HW_ATL2_MIF_SHARED_BUFFER_*` for firmware shared buffers, and `HW_ATL2_MIF_BOOT_REG_ADR` plus host request interrupt addresses for boot coordination.

## Control Flow
The header has no runtime flow, but its address macros define how loops in `hw_atl2.c` and `hw_atl2_llh.c` step through queue, filter, table, and buffer entries.

## Dependencies
The file assumes kernel macros such as `BIT` are visible from include context. It is consumed by `hw_atl2_llh.c`, `hw_atl2.c`, and `hw_atl2_utils.c` where register access functions perform the actual IO.

## Integration Points
This is the binding between the driver and ATL2 silicon register layout. Firmware utilities use the MIF regions and boot registers; hardware initialization uses RPF, RSS, TX, and ART fields.

## Risks
Generated register headers are high blast-radius files: a single address, mask, or shift error can break filtering, firmware communication, or queue steering. Some address macros return zero for out-of-range queues, so caller-side bounds bugs may target register zero. The shared-buffer macros expose fixed regions and provide no length checks.

## Test/Build Signals
Build verifies macro syntax and consumers. Runtime verification includes successful firmware reboot/init, correct action resolver behavior, working 8-TC and 4-TC queue mapping, and expected TX scheduler rate limiting under traffic tests.
