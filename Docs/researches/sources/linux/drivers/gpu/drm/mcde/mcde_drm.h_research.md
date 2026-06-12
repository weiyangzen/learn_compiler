# Research: sources/linux/drivers/gpu/drm/mcde/mcde_drm.h

## Purpose
This header defines shared MCDE driver state, common MCDE base-register macros, flow-mode enumeration, and cross-file function prototypes. It is the internal interface between the platform driver, display pipe, DSI bridge, and clock-divider implementation.

## Important APIs and Data Structures
`enum mcde_flow_mode` describes command, video, TE, BTA, oneshot, and DPI formatter flow policies. `struct mcde` embeds `struct drm_device` and stores device pointers, panel/bridge/connector state, the simple display pipe, DSI device, DPI flag, stride, flow counters/locks, MMIO base, clocks, FIFO divider clocks, FIFO register lock, and regulators. `to_mcde()` converts from `drm_device` to `struct mcde`; `mcde_flow_is_video()` identifies video-flow modes.

## Control Flow
The header itself has no flow, but its fields drive cross-file sequencing. Probe initializes regulators, clocks, and `regs`; DSI binding fills `mdsi`, `bridge`, and `flow_mode`; display enable reads `flow_mode`, `dpi_output`, clocks, and regulators; IRQ handling updates `flow_active` under `flow_lock`.

## Dependencies
It depends on DRM simple KMS declarations and MIPI DSI forward declarations through included headers in consumers. The register macros are shared with `mcde_drv.c` for global MCDE control and interrupt state.

## Integration Points
All MCDE implementation files include or rely on this header. It exposes `mcde_dsi_driver` for component registration, DSI bridge helpers for display enable/disable, display init/IRQ APIs for the platform driver, and the clock-divider initializer for display setup.

## Risks
`struct mcde` is shared mutable state across IRQ, bridge, and atomic display paths, so lock ownership must remain clear. `flow_active` is protected by `flow_lock`, and FIFO clock-register access is protected by `fifo_crx1_lock`; bypassing those locks in new code would create register races.

## Test and Build Signals
Build signals include all MCDE objects compiling with consistent prototypes. Runtime validation includes component binding, DSI/DPI mode enable, IRQ flow handling, and successful power transitions using the shared regulator and clock fields.
