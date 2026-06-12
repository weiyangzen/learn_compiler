# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-gen3.c

## Purpose

This file implements VFE generation-3 hardware operations for newer Qualcomm CAMSS variants. It is intentionally compact: it provides register address selection for VFE_690/VFE_780 style bus clients, starts/stops/updates RDI write masters, delegates most streaming state to the shared VFE v2 helpers, and exposes a `vfe_hw_ops` table.

## Important APIs/Data Structures

- `vfe_ops_gen3` is the exported `struct vfe_hw_ops` table used by resource descriptions in `camss.c`.
- `vfe_wm_start()`, `vfe_wm_stop()`, and `vfe_wm_update()` program gen3 bus write-master registers.
- `vfe_reg_update()` and `vfe_reg_update_clear()` forward register-update requests to the CSID-side helper `camss_reg_update()`.
- `vfe_subdev_init()` installs `vfe_video_ops_gen3`, which uses `vfe_queue_buffer_v2()` and `vfe_flush_buffers()`.
- Macros such as `IS_VFE_690()`, `BUS_REG_BASE`, and `RDI_WM()` encode variant-specific base offsets and RDI bus-client IDs.

## Control Flow

The VFE v2 shared enable path reserves a line-mapped WM, calls `vfe_wm_start()`, then uses `vfe_wm_update()` and `vfe_reg_update()` as buffers become available. `vfe_wm_start()` maps logical RDI line IDs to bus clients, disables bus-input clock gating, sets frame increment according to VFE_690 versus VFE_780 address semantics, applies default image width/stride/packer settings, disables downscaling on VFE_690 top core config, enables one IRQ per frame, enables MMU prefetch, and finally enables the WM. `vfe_wm_update()` writes the image address, shifting by 8 on non-690 hardware. `vfe_wm_stop()` clears WM configuration. Reset and halt are minimal: `vfe_global_reset()` completes reset immediately and `vfe_halt()` relies on output disable.

## Dependencies

The file uses Linux MMIO helpers, interrupt types, and shared CAMSS/VFE headers. It depends on `vfe_is_lite()`, `vfe_hw_version()`, `vfe_disable()`, `vfe_enable_v2()`, `vfe_buf_done()`, `vfe_queue_buffer_v2()`, `vfe_flush_buffers()`, and `camss_reg_update()` from the shared CAMSS subset.

## Integration Points

Resource tables in `camss.c` select `vfe_ops_gen3` for newer SoCs. `camss-vfe.c` invokes the table during subdevice initialization, power/reset, stream enable/disable, buffer completion, and register updates. Gen3 does not process its own VFE IRQ in `vfe_isr()`; completion is integrated through CSID/global CAMSS callbacks such as `camss_buf_done()` and `camss_reg_update()`.

## Risks

The register mapping is highly SoC dependent. Incorrect `CAMSS_8775P`/`CAMSS_8300` classification or `is_lite` resource metadata changes the bus base, RDI WM offset, frame increment encoding, and image address encoding. The v2 path comments note a 1:1 line-to-WM mapping that is not suitable for PIX streams, so gen3 usage is effectively RDI-focused. The no-op IRQ and immediate reset completion mean error detection depends on upstream CSID/VFE integration rather than local interrupt status.

## Test/Build Signals

Build coverage requires SoC resource entries referencing `vfe_ops_gen3`. Runtime signals include valid RDI capture on VFE_690 and VFE_780 derived hardware, correct DMA addresses for both shifted and unshifted address modes, no blank frames after WM start, and clean stream-off without requiring an explicit halt interrupt.
