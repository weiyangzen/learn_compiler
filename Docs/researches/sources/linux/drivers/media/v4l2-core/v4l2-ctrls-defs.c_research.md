# Research: sources/linux/drivers/media/v4l2-core/v4l2-ctrls-defs.c

## Purpose

This file is the central table-driven definition source for standard V4L2 controls. It maps control IDs to menu labels, integer-menu values, user-visible names, default control types, ranges, defaults, and standard flags. The control core uses it to build standard controls without each driver duplicating metadata.

## Important APIs/Data Structures

- `v4l2_ctrl_get_menu(u32 id)` returns static NULL-terminated string menu arrays for standard menu controls.
- `v4l2_ctrl_get_int_menu(u32 id, u32 *len)` returns static `s64` arrays and lengths for integer-menu controls such as VPX partition/ref-frame counts.
- `v4l2_ctrl_get_name(u32 id)` returns the human-readable name for a standard control ID.
- `v4l2_ctrl_fill(u32 id, ...)` fills name, `enum v4l2_ctrl_type`, minimum, maximum, step, default, and flags for control constructors.
- Static menu tables cover user, codec, camera, FM, flash, JPEG, image source/processing, DV, radio, tuner, detection, stateless codec, AV1, HEVC, and colorimetry controls.

## Control Flow

Each exported function is a large switch on the V4L2 control ID. `v4l2_ctrl_get_menu()` first declares menu string arrays local to the function and returns the matching array for known menu controls; unknown IDs return `NULL`. `v4l2_ctrl_get_int_menu()` performs the same role for fixed integer-choice arrays and sets `*len` to zero for unknown IDs.

`v4l2_ctrl_get_name()` maps IDs to strings, grouped to match the ordering in V4L2 public headers. `v4l2_ctrl_fill()` starts by resolving the name and clearing flags, then classifies controls by type: boolean, integer, button, menu, integer menu, string, class, bitmask, integer64, unsigned array element types, compound codec structures, area, and colorimetry types. A final switch overlays standard flags such as `UPDATE`, `SLIDER`, `READ_ONLY`, `WRITE_ONLY`, `EXECUTE_ON_WRITE`, `VOLATILE`, `MODIFY_LAYOUT`, and `DYNAMIC_ARRAY`.

## Dependencies

The file depends on `media/v4l2-ctrls.h` for control IDs, type constants, and flags, and on `linux/export.h` for exported symbols. It is otherwise self-contained: it does not allocate memory, lock, touch hardware, or call into drivers.

## Integration Points

- `v4l2-ctrls-core.c` calls `v4l2_ctrl_fill()` from standard constructors and `v4l2_ctrl_get_menu()`/`v4l2_ctrl_get_int_menu()` when menu metadata is not driver-provided.
- Query APIs expose the names, types, ranges, defaults, and flags derived from this file to userspace.
- Drivers rely on these definitions when creating standard controls with minimal metadata, so changes here alter default userspace ABI presentation.
- Stateless codec controls created by drivers derive their compound type and dynamic-array flags here before core validation and storage allocation.

## Risks

The main risk is metadata mismatch with public UAPI headers. The comments repeatedly require switch ordering to match header ordering; drift makes maintenance and review harder and can hide missing controls. Wrong type/range/default values can cause constructors to reject controls, expose wrong query data, or validate incorrectly later in the core. Missing menu entries or incorrect menu lengths break `VIDIOC_QUERYMENU` and standard menu constructors. Flag mistakes have behavioral impact: for example, missing `READ_ONLY`, `VOLATILE`, `EXECUTE_ON_WRITE`, or `DYNAMIC_ARRAY` changes ioctl semantics.

## Test/Build Signals

Build signals include successful compilation of V4L2 core and drivers that call all standard constructor variants. Runtime signals include `VIDIOC_QUERYCTRL`, `VIDIOC_QUERY_EXT_CTRL`, and `VIDIOC_QUERYMENU` coverage across all control classes, plus constructor tests for menu, integer-menu, string, class, bitmask, compound, and dynamic-array controls. ABI review should compare this file against `v4l2-controls.h`/`videodev2.h` whenever new control IDs are added.
