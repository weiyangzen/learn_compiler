# Research: sources/linux/drivers/usb/dwc3/core.h

## Purpose
`core.h` is the shared contract for the DWC3 driver family. It defines register offsets, bit fields, hardware revision helpers, event formats, endpoint/request/controller structures, feature flags, and cross-file prototypes used by core, host, gadget, DRD, debugfs, ULPI, and platform glue code.

## Important APIs/Data Structures
Major data structures are `struct dwc3`, `struct dwc3_ep`, `struct dwc3_request`, `struct dwc3_event_buffer`, `struct dwc3_hwparams`, `struct dwc3_trb`, `union dwc3_event`, `struct dwc3_event_depevt`, `struct dwc3_event_devt`, `struct dwc3_event_gevt`, and `struct dwc3_gadget_ep_cmd_params`. `struct dwc3` carries the global controller state: devices, resources, clocks, resets, PHY handles, registers, role fields, OTG state, gadget state, event buffers, cached hardware params, workarounds, runtime flags, debugfs state, and PM flags.

Key constants include maximum port and endpoint counts, event-buffer sizes, role codes, event IDs, register address ranges, `GCTL.PrtCapDir` values, PHY control bits, endpoint command bits, TRB control bits, OTG register bits, and many revision identifiers. Inline helpers and macros include `DWC3_IP_IS()`, `DWC3_VER_IS*()`, `dwc3_mdwidth()`, `work_to_dwc()`, `dwc3_pre_set_role()`, and `dwc3_pre_run_stop()`.

## Control Flow
This header does not execute top-level control flow, but it shapes control flow through conditional prototypes. Host, gadget, DRD, PM, and ULPI functions are declared when their Kconfig options are enabled and replaced with no-op inline stubs otherwise. That lets `core.c`, `drd.c`, debugfs, and glue code compile across host-only, gadget-only, and dual-role builds while keeping call sites mostly uniform.

The register/bit definitions also encode the driver’s hardware programming model. `core.c` reads `GHWPARAMS*` into `struct dwc3_hwparams`, uses macros to infer IP revision/capability, and drives `GCTL`, `GUSB2PHYCFG`, `GUSB3PIPECTL`, `GEVNT*`, and device endpoint command registers. Gadget event handling and debug decoding rely on the packed event structs and TRB layouts matching hardware event-buffer data.

## Dependencies
`core.h` includes Linux device, locking, list, DMA, debugfs, waitqueue, workqueue, USB gadget/OTG/role, ULPI, PHY, and power-supply headers. It is consumed by almost every DWC3 source file and assumes local register I/O helpers will interpret offsets relative to `struct dwc3::regs`.

## Integration Points
The header is the integration boundary between generic DWC3 code and optional subsystems. `struct dwc3_glue_ops` allows flattened glue drivers such as i.MX to observe role/run-stop transitions. Exported prototypes let glue drivers call common core and PM functions. `DWC3_HAS_PERIPHERAL`, `DWC3_HAS_XHCI`, and `DWC3_HAS_OTG` provide feature flags for driver data. Debugfs and trace helpers use event and TRB layouts from this file to present hardware state.

## Risks
Because this header encodes hardware ABI, incorrect bit masks, register offsets, packed bitfield layout, or revision comparisons can affect many files at once. `DWC3_IP_IS()` and related macros depend on a local variable named `dwc`, making them concise but context-sensitive. Stub functions can hide missing Kconfig support by returning success, so runtime behavior must be checked in the relevant build configuration. `struct dwc3` is broad and shared across interrupt, PM, role-switch, and gadget paths, so additions need clear locking and lifetime rules.

## Test/Build Signals
Build signals come from compiling several Kconfig matrices: host-only, gadget-only, dual-role, ULPI enabled/disabled, PM enabled/disabled, and debugfs enabled/disabled. Runtime validation should show correct IP/revision detection, endpoint/TRB event decoding, role switching through `GCTL.PrtCapDir`, and no structure-layout mismatches in hardware event parsing.
