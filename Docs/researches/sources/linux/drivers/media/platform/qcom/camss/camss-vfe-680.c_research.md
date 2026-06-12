# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-680.c

## Purpose
This file implements VFE 680 hardware operations for newer full and lite CAMSS VFE blocks. It programs RDI bus write clients, disables local IRQ handling for the current RDI mode, provides reset/halt stubs expected by the common VFE v2 framework, and routes register-update requests through CAMSS-level helpers.

## Important APIs/Data Structures
The exported `vfe_ops_680` table provides reset, version, ISR, PM-domain, v2 enable/disable, WM start/stop/update, buffer done, and reg-update hooks. Register macros use `vfe_is_lite(vfe)` to select full versus lite offsets. `RDI_WM(n)` maps logical RDI to bus write clients, offsetting full VFE clients by 24 while lite starts at 0. `vfe_disable_irq()` masks top and bus interrupt groups because this backend does not process VFE RDI IRQs locally.

## Control Flow
`vfe_global_reset()` does not write hardware reset registers; it immediately completes `reset_complete` because this generation has no global reset sequence in this backend. The ISR intentionally returns `IRQ_HANDLED` without decoding status. `vfe_wm_start()` configures the mapped RDI client with image dimensions, frame increment, packer, no frame drops, one IRQ per frame, MMU prefetch, disables local IRQ masks, and enables the write client. `vfe_wm_update()` writes the next image address. `vfe_wm_stop()` disables the client. Register update and clear call `camss_reg_update()` with the VFE id and line/port id.

## Dependencies
The file depends on Linux MMIO/interrupt APIs and common CAMSS/VFE helpers from `camss-vfe.h`. It uses `vfe_enable_v2()`, `vfe_disable()`, `vfe_buf_done()`, PM-domain helpers, `vfe_is_lite()`, and CAMSS top-level `camss_reg_update()` to share one implementation across VFE variants.

## Integration Points
The common VFE core selects `vfe_ops_680`, installs `vfe_video_ops_680`, and manages buffer queues and output state. This file owns the hardware register layout for VFE 680 write clients while delegating stream policy and register-update completion to common CAMSS/VFE infrastructure.

## Risks
Full/lite offset selection is a central risk; a wrong resource flag can make all MMIO writes target invalid hardware. The ISR and reset paths are intentionally minimal, so diagnostics, reset semantics, and stop correctness rely heavily on common output disable paths and CAMSS-level register-update handling. Bus write-client defaults such as packer/image config and prefetch must match the formats exposed by the common VFE format tables.

## Test/Build Signals
Signals include immediate reset completion, RDI streaming on full and lite blocks, frame buffer completion through common v2 handling, correct image address updates, and no stalls around `camss_reg_update()`. Build validation should ensure the `vfe_hw_ops` table remains compatible with the common VFE core.
