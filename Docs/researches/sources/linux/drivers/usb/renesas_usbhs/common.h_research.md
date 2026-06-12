# Research: sources/linux/drivers/usb/renesas_usbhs/common.h

## Purpose

This header defines the shared Renesas USBHS register map, bit fields, core private state, and internal helper prototypes used by the common, mode, FIFO, pipe, and SoC callback files.

## Important APIs/Data Structures

The header defines register offsets such as `SYSCFG`, `DVSTCTR`, FIFO registers, interrupt registers, USB request registers, pipe registers, device-address registers, and `SUSPMODE`. It also defines bit fields for system control, device state, interrupt status/enable, pipe configuration, FIFO status, PID handling, transaction counters, and hub/device speed encoding.

`struct usbhs_priv` is the central driver-private structure. It contains the MMIO base, IRQ, platform callbacks, driver parameters, hotplug delayed work, platform device, optional extcon device, spinlock, `usbhs_mod_info`, `usbhs_pipe_info`, `usbhs_fifo_info`, generic PHY pointer, reset control, and up to two clocks.

## Control Flow

The header itself has no runtime flow, but it establishes the calling contracts for common operations: register access, system mode control, USB request access, bus/VBUS operations, device configuration, interrupt status clearing, hotplug scheduling, and conversions between platform devices, devices, locks, and private state.

## Dependencies

It includes Linux clock, extcon, platform device, reset, and `linux/usb/renesas_usbhs.h`, then includes `mod.h` and `pipe.h` after forward declaring `struct usbhs_priv`. This ordering lets mode and pipe headers reference the shared private object without circular type failures.

## Integration Points

Every listed Renesas USBHS implementation file includes this header directly or indirectly. `mod.c` uses interrupt and private-state definitions, `pipe.c` uses register and bit definitions for pipe setup, `fifo.c` uses FIFO/interrupt bits, `common.c` owns the helper implementations, and SoC files consume `struct usbhs_priv` plus register helpers for platform callbacks.

## Risks

Register definitions encode hardware-specific assumptions shared across the whole driver; a wrong bit definition can break unrelated modules. The header includes both `mod.h` and `pipe.h`, while those headers also include or depend on common definitions, so include-order changes can cause circular dependency problems. `struct usbhs_priv` is broad shared state, making ownership boundaries important for fields like `phy`, `clks`, and module/pipe/FIFO info.

## Test/Build Signals

Build validation is broad: all Renesas USBHS objects must compile with this header included. Runtime validation is indirect through correct register programming: mode selection, interrupt enable/clear, pipe configuration, FIFO access, bus reset, and device-address setup should all produce expected hardware behavior.
