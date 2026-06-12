# Research: sources/linux/drivers/usb/dwc3/dwc3-apple.c

## Purpose
`dwc3-apple.c` is the Apple Silicon DWC3 glue driver. It implements a platform-specific bring-up/tear-down sequence where the Type-C/PHY state must be established before DWC3 can safely initialize host or gadget mode, and where disconnects require full controller shutdown to keep the PHY and eUSB2 repeater synchronized.

## Important APIs/Data Structures
`enum dwc3_apple_state` tracks `PROBE_PENDING`, `NO_CABLE`, `HOST`, and `DEVICE`. `struct dwc3_apple` embeds `struct dwc3`, stores the platform device, DWC3 core resource, Apple-specific MMIO, reset control, role switch, mutex, and state. Apple CIO register constants cover LFPS, bandwidth negotiation, and link timer settings. Key helpers include Apple register read/write/mask functions, `dwc3_apple_core_probe()`, `dwc3_apple_core_init()`, `dwc3_apple_init()`, `dwc3_apple_exit()`, and USB role-switch get/set callbacks.

## Control Flow
Probe allocates state, gets and asserts reset, stores the named `"dwc3-core"` resource, maps `"dwc3-apple"` registers, leaves DWC3 unprobed in `DWC3_APPLE_PROBE_PENDING`, and registers a USB role switch. The first non-`NONE` role switch takes the mutex, exits any previous state, configures the USB2 PHY mode while powered off, deasserts reset, probes or reinitializes the DWC3 core with `skip_core_init_mode`, programs Apple CIO registers, sets DWC3 host or peripheral `dr_mode`/`PrtCapDir`, enables SUSPHY before USB3 PHY mode selection, and finally starts xHCI host or gadget mode.

Every disconnect or mode change calls `dwc3_apple_exit()`, which exits host/gadget, enables SUSPHY for PHY shutdown semantics, calls `dwc3_core_exit()`, transitions to `NO_CABLE`, and asserts reset. Remove unregisters role-switch, exits current state, and calls `dwc3_core_remove()` only if core probe actually occurred.

## Dependencies
The driver depends on platform, OF, reset, mutex, USB role switch, PHY APIs reached through embedded DWC3 state, and local `glue.h`/core APIs. It calls `dwc3_core_probe()`, `dwc3_core_init()`, `dwc3_core_exit()`, `dwc3_core_remove()`, `dwc3_set_prtcap()`, `dwc3_enable_susphy()`, `dwc3_host_init()`, `dwc3_host_exit()`, `dwc3_gadget_init()`, and `dwc3_gadget_exit()`.

## Integration Points
Unlike simple OF wrappers, this driver embeds `struct dwc3` and directly invokes the common core with clocks/resets ignored and mode init skipped. USB role-switch notifications are the primary integration with Type-C state. The driver relies on PHY providers responding to `phy_set_mode()` in a platform-specific order and uses Apple vendor registers discovered from XNU behavior to stabilize USB3 operation.

## Risks
The hardware sequence is extremely order-sensitive: the comments document cases that can break the port until PHY, DWC3, or full SoC reset. DWC3 core probe is intentionally deferred until cable role is known, which makes remove logic state-dependent. `dwc3_apple_remove()` obtains driver data via `platform_get_drvdata(pdev)`, but this file does not visibly call `platform_set_drvdata()`, so that path depends on side effects from `dwc3_core_probe()` after the first role switch and is risky if remove occurs while still probe-pending. Role changes must hold the mutex to avoid concurrent teardown/init.

## Test/Build Signals
Build with Apple compatible `"apple,t8103-dwc3"`, USB role switch, reset, PHY, host, and gadget support. Runtime signals include role-switch registration before any DWC3 probe, successful first cable-triggered core probe, clean host/device mode changes, no xHCI/gadget access after disconnect shutdown, correct reset assertion on disconnect/remove, and no failures in repeated connect/disconnect/orientation changes.
