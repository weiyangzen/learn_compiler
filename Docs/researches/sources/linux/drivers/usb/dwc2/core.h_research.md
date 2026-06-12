# Research: sources/linux/drivers/usb/dwc2/core.h

## Purpose
`core.h` is the central private contract for the DWC2 driver. It defines endpoint/request state, controller parameters, autodetected hardware properties, register-backup structures, scheduler constants, the main `dwc2_hsotg` state object, register access helpers, mode/capability helpers, and cross-file function declarations.

## Important APIs/Data Structures
- `struct dwc2_hsotg_ep` stores gadget endpoint state, request queues, FIFO state, descriptor-DMA state, direction, endpoint index, halt/wedge flags, periodic/isoc state, and target-frame tracking.
- `struct dwc2_hsotg_req` wraps `struct usb_request` with queue linkage and bounce-buffer bookkeeping.
- `struct dwc2_core_params` stores chosen driver configuration such as OTG caps, speed, PHY type, FIFO sizes, DMA modes, power-down mode, LPM, scheduler options, and gadget/host settings.
- `struct dwc2_hw_params` stores hardware-discovered operation mode, architecture, FIFO capacity, DMA support, endpoint/channel counts, PHY support, SNPS ID, and feature bits.
- `struct dwc2_gregs_backup`, `dwc2_dregs_backup`, and `dwc2_hregs_backup` preserve global, device, and host registers across power states.
- `struct dwc2_hsotg` is the main device state and contains device resources, mode state, role switch, power flags, locks, work/timer items, debugfs state, host scheduling state, gadget state, and backup structs.
- Inline `dwc2_readl`/`dwc2_writel` centralize register endian swapping.

## Control Flow
The header defines compile-time control flow through `IS_ENABLED(CONFIG_USB_DWC2_HOST)`, `CONFIG_USB_DWC2_PERIPHERAL`, and `CONFIG_USB_DWC2_DUAL_ROLE`. When a mode is disabled, many host/gadget functions become inert inline stubs. Runtime helpers such as `dwc2_is_host_mode` and `dwc2_is_device_mode` read `GINTSTS_CURMODE_HOST` directly from hardware.

## Dependencies
It includes Linux ACPI, PHY, regulator, gadget, OTG, USB PHY APIs, and local `hw.h`. The declarations connect to implementations in `core.c`, `core_intr.c`, `drd.c`, `debugfs.c`, and other host/gadget/platform files outside this work item.

## Integration Points
Every DWC2 source uses this header to share controller state and function contracts. The `dwc2_hsotg` object ties platform resources, host HCD state, gadget state, role-switch state, debugfs, and PM backup data together. Host and gadget code integrate through shared locks, state flags, register helpers, and mode-aware stub declarations.

## Risks
The header is large and mode-conditional; mismatches between Kconfig, Makefile object inclusion, and stubs can create link or behavior gaps. `dwc2_hsotg` fields are protected by `hsotg->lock` in many paths but not universally, so callers must observe local locking rules. Register helpers handle byte swap, but direct register access elsewhere can bypass it. Numerous parameters are constrained by hardware limits; invalid values must be filtered before use.

## Test/Build Signals
Compile all three DWC2 modes to validate conditional fields and stubs. Runtime coverage comes from host scheduling, gadget endpoint operation, DRD role switching, PM transitions, debugfs register access, and interrupt handling all sharing the same `dwc2_hsotg` state. `CONFIG_USB_DWC2_TRACK_MISSED_SOFS` adds extra host fields that need separate build coverage.
