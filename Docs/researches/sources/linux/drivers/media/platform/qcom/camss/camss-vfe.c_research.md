# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe.c

## Purpose

This file is the shared VFE module implementation for Qualcomm CAMSS. It defines VFE line formats, common buffer/output helpers, power and clock management, V4L2 subdevice pad operations, stream control glue, and registration of VFE subdevices plus their capture video nodes.

## Important APIs/Data Structures

- Exported format sets: `vfe_formats_rdi_8x16`, `vfe_formats_pix_8x16`, `vfe_formats_rdi_8x96`, `vfe_formats_pix_8x96`, `vfe_formats_rdi_845`, and `vfe_formats_pix_845`.
- Shared v2 output APIs: `vfe_enable_v2()`, `vfe_disable()`, `vfe_get_output_v2()`, `vfe_enable_output_v2()`, `vfe_queue_buffer_v2()`, and `vfe_buf_done()`.
- Common resource APIs: `msm_vfe_subdev_init()`, `msm_vfe_register_entities()`, `msm_vfe_unregister_entities()`, and `msm_vfe_genpd_cleanup()`.
- Power/clock APIs: `vfe_get()`, `vfe_put()`, `vfe_pm_domain_on()`, `vfe_pm_domain_off()`, `vfe_reset()`, and `vfe_hw_version()`.
- Buffer helpers: `vfe_buf_add_pending()`, `vfe_buf_get_pending()`, `vfe_flush_buffers()`, `vfe_reserve_wm()`, `vfe_release_wm()`, and `vfe_put_output()`.
- V4L2 pad/selection operations implement media-bus code enumeration, frame-size limits, format get/set, compose, and crop handling.

The main data structures are `struct vfe_device`, `struct vfe_line`, `struct vfe_output`, `struct vfe_hw_ops`, and `struct camss_video`.

## Control Flow

Initialization starts in `msm_vfe_subdev_init()`: it validates line count, stores resources, calls hardware `subdev_init`, attaches optional genpd by name or legacy ID, maps the VFE and optional VBIF MMIO resources, requests the VFE IRQ, builds per-clock descriptors and frequency tables, initializes locks/completions, assigns line IDs, sets video node types, and selects RDI or PIX format tables per line.

Power-on through `vfe_get()` attaches the hardware power domain, resumes runtime PM, computes required VFE clock rates from upstream sensor pixel clocks and bits-per-pixel, enables clocks, resets hardware, clears output maps, initializes outputs, and logs hardware version. Additional users only validate that current clock rates are high enough. `vfe_put()` decrements the power reference, halts if streaming occurred, disables clocks, drops runtime PM, and detaches power-domain links on the final put.

Streaming enters from `vfe_set_stream()`, which marks the output reserved and dispatches to the selected hardware ops. The v2 path maps line IDs one-to-one to WM IDs, starts the WM, seeds up to `CAMSS_INIT_BUF_COUNT` active buffers from the pending list, and updates hardware addresses with register updates. Buffer completion shifts the active buffer queue, pulls pending buffers, updates hardware when possible, decrements `gen2.active_num` on starvation, and completes the vb2 buffer.

Pad format control clamps sink formats to supported codes and dimensions, derives source codes through `vfe_src_pad_code()`, and for PIX lines ties source dimensions to crop selection. Compose and crop are constrained by maximum scaler ratio, minimum dimensions, and line-based WM alignment. `msm_vfe_register_entities()` registers one V4L2 subdevice and one immutable linked video node per VFE line.

## Dependencies

This file depends on Linux clocks, completions, PM domains, platform resources, runtime PM, spinlocks, V4L2 subdev/media-controller APIs, and vb2 through `camss-video.h`. It calls helpers from `camss.c` for clock margins, sensor pixel clocks, and media graph traversal. Register-level behavior is delegated through `struct vfe_hw_ops` supplied by generation-specific files.

## Integration Points

`camss.c` calls `msm_vfe_subdev_init()` during platform probe and `msm_vfe_register_entities()` during media graph registration. `camss-video.c` calls VFE `camss_video_ops` to queue and flush buffers. Hardware files such as gen1/gen3 provide `vfe_hw_ops` implementations consumed here. CSID-side code can call into `camss_buf_done()`/`camss_reg_update()`, which route to the VFE ops and shared helpers.

## Risks

Clock-rate calculation depends on upstream sensor pixel-rate controls and selected media-bus formats; missing controls force fallback behavior and can over- or under-provision clocks. The v2 output path has a fixed line-to-WM mapping and explicitly notes that it will not work for PIX streams. Format propagation and crop/compose recursion must remain stable to avoid invalid pad state. Power reference and stream reference counters are protected by separate locks, so error unwinding must preserve both. `vfe_flush_buffers()` returns buffers but does not clear `output->buf[0]` or `buf[1]`, which is acceptable only when surrounding stop/reset paths prevent reuse.

## Test/Build Signals

Build signals include all hardware ops tables matching `struct vfe_hw_ops`, all resource tables providing valid clock/reg/interrupt names, and successful media-controller registration. Runtime signals include clean probe, VFE reset completion, correct `/dev/video*` node creation per line, format enumeration and crop/compose ioctls working, stream-on/off with vb2 buffers completing, clock-rate errors only for genuinely unsupported sensor rates, and no power-count or WM-map errors in logs.
