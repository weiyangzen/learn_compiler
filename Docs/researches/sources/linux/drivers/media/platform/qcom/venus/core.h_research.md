# Research: sources/linux/drivers/media/platform/qcom/venus/core.h

## Purpose
This header defines the central Venus driver state model: platform resources, core state, instance state, format descriptors, controls, buffers, and helper predicates used across the Venus driver.

## Important APIs/Data Structures
Key structures are `struct venus_resources`, `struct venus_core`, `struct venus_inst`, `struct venus_format`, `struct venus_buffer`, `struct vdec_controls`, `struct venc_controls`, `struct clock_data`, and `struct venus_ts_metadata`. It also defines VPU version enums, pixel-format IDs, decoder/encoder state enums, `IS_V*`/`IS_IRIS*` predicates, `venus_caps_by_codec()`, firmware revision helpers, and `venus_close_common()`.

## Control Flow
The header has inline lookup and predicate routines only. `venus_caps_by_codec()` scans `core->caps` for a codec/domain match; firmware revision helpers compare the parsed running firmware version against required values.

## Dependencies
It depends on kernel lists/bitops, V4L2 controls/devices, vb2 V4L2 buffers, and Venus HFI/platform/debugfs helper headers.

## Integration Points
Nearly every Venus source file shares these structures. HFI stores its private pointer in `core->priv`, firmware populates `core->fw`, PM uses clock/power-domain fields, helpers mutate `venus_inst` queues and buffer sizes, and decoder/encoder frontends consume controls and state enums.

## Risks
This is a broad ABI within the driver, so field changes have wide blast radius. Mixed locking domains (`core->lock`, `pm_lock`, `inst->lock`, queue locks) require careful ownership. Bitfield and state fields are used across IRQ, workqueue, runtime PM, and ioctl paths.

## Test/Build Signals
Compile errors quickly expose structure or macro regressions. Runtime signals include correct codec capability exposure, instance lifecycle stability, suspend/resume safety, and absence of queue or state-machine races during streaming.
