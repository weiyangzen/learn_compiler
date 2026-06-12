# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_mac.h

## Purpose
This header exposes the Sunplus MAC/switch programming API to the platform driver and reset paths.

## Important APIs/Data Structures
It declares hardware start/stop, MAC address add/delete, full hardware initialization, RX mode update, common MAC initialization, and soft reset helpers. All functions operate on `struct spl2sw_common *` or `struct spl2sw_mac *`.

## Control Flow
The header has no executable flow. Its prototypes define the control points used by netdev open/stop, probe, RX mode changes, MAC address changes, and timeout recovery.

## Dependencies
The structures are defined in `spl2sw_define.h`; consumers need that header included first or indirectly.

## Integration Points
`spl2sw_driver.c` calls most of these functions directly. `spl2sw_mac.c` implements them and uses descriptor helpers and register definitions.

## Risks
The API exposes low-level hardware transitions without encoding preconditions such as descriptors being initialized, interrupts being quiesced, or ports being stopped.

## Test/Build Signals
Build failures catch signature mismatch. Runtime validation follows from successful probe, open/stop, filter changes, MAC address updates, and reset recovery.
