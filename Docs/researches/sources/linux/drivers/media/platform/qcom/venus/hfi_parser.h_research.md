# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_parser.h

## Purpose
`hfi_parser.h` exposes the HFI capability parser and inline helpers for retrieving min, max, and step values from parsed platform capabilities. It is the small public interface between firmware/platform capability discovery and the rest of the Venus driver.

## Important APIs/Data Structures
The exported function is `hfi_parser()`. The inline helper family starts with `get_cap(inst, type, which)` and wraps it with `cap_min()`, `cap_max()`, `cap_step()`, and specific accessors for frame width, frame height, frame rate, maximum video cores, and maximum macroblocks per frame.

The helpers operate on `struct venus_inst`, `struct venus_core`, `struct hfi_plat_caps`, and `struct hfi_capability`. `WHICH_CAP_MIN`, `WHICH_CAP_MAX`, and `WHICH_CAP_STEP` select the field returned from a matching capability entry.

## Control Flow
`get_cap()` looks up the capability set matching `inst->hfi_codec` and `inst->session_type`, scans its `caps[]` array for `capability_type`, then returns the requested `min`, `max`, or `step_size`. Missing caps or unsupported selector values return zero. The dedicated helpers are thin wrappers with no side effects.

## Dependencies
This header depends on `core.h` for `struct venus_inst`, `struct venus_core`, and `venus_caps_by_codec()`. It also depends on HFI capability constants such as `HFI_CAPABILITY_FRAME_WIDTH` and `HFI_CAPABILITY_MAX_VIDEOCORES` being visible through the included core/HFI headers.

## Integration Points
Decoder format negotiation uses `frame_width_min/max/step()` and `frame_height_min/max/step()` to clamp and enumerate supported frame sizes. Power management uses `core_num_max()` to decide codec-core placement. Buffer sizing and platform logic can use `mbs_per_frame_max()` when translating capability data to allocation limits.

## Risks
Zero is both the failure return and a possible numeric value for some capabilities, so callers must know whether zero is meaningful. Inline helpers hide missing capability data until later negotiation or runtime setup. Because all helpers dereference `inst->core`, they require initialized instances with parsed capabilities.

## Test/Build Signals
The header is validated by compiling users such as `vdec.c`, `pm_helpers.c`, and capability parsing code. Runtime signals are sane V4L2 frame-size enumeration, accepted format clamping, correct max video core decisions, and nonzero width/height limits during instance initialization.
