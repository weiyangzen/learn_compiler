# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-340.c

## Purpose
This file implements CAMSS VFE/TFE 340 hardware operations. It is a compact TFE-style RDI capture backend with bus-client programming, reset/interrupt handling, and mappings between common VFE line ids and TFE interface/subgroup ids.

## Important APIs/Data Structures
`enum tfe_iface` maps common lines to PIX/RDI hardware interfaces, while `enum tfe_subgroups` maps bus buffer-done subgroups back to common VFE lines. `RDI_WM(n)` maps RDI index to bus client id 7..9. The exported `vfe_ops_340` provides reset, ISR, PM-domain, subdev init, v2 enable/disable, WM start/stop/update, buffer done, and reg-update callbacks.

## Control Flow
`vfe_global_reset()` enables reset-done IRQ and resets the core. The ISR clears top IRQs, handles reset completion, then reads and clears bus IRQ status when the bus-write top bit is set. Bus RUP bits clear `vfe->reg_update` by line; bus buffer-done subgroup bits call `vfe_buf_done()` for the mapped line. Bus violation and overflow statuses are logged and overflow bits are cleared. `vfe_wm_start()` configures the RDI bus client for plain frame mode, frame increment, packer format, no frame drops, one IRQ per frame, enables IRQs, and enables the client.

## Dependencies
The file uses Linux bitfield helpers, MMIO, interrupts, and common CAMSS/VFE APIs. It relies on `vfe_enable_v2()`, `vfe_disable()`, `vfe_queue_buffer_v2()`, `vfe_flush_buffers()`, `vfe_buf_done()`, `vfe_isr_reset_ack()`, and PM-domain helpers.

## Integration Points
The common VFE resource table binds this implementation as `vfe_ops_340`. It expects the common VFE line model and v2 buffer queueing to manage output state while this file owns TFE-specific bus-client registers and IRQ decoding.

## Risks
Line/interface mapping helpers warn and fall back for invalid ids, which prevents crashes but can hide bad caller state. The TODO notes that port id handling is not yet differentiated for non-RDI/statistics outputs. Register update lacks explicit memory barriers compared with older VFE files, so ordering assumptions rely on relaxed writes being sufficient for this hardware path.

## Test/Build Signals
Runtime validation should include reset-done logs, RDI0-2 streaming with frame buffers completed via subgroup IRQs, absence of bad-config/input/image-size violation logs, and overflow status staying zero. Build signals include availability of `linux/bitfield.h` and matching `struct vfe_hw_ops` fields.
