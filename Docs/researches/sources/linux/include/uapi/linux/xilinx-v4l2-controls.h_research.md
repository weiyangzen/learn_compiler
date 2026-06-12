# Research: sources/linux/include/uapi/linux/xilinx-v4l2-controls.h

## Purpose
Defines Xilinx-specific V4L2 control IDs for video test pattern generator controls.

## Important APIs/data structures
Exports `V4L2_CID_XILINX_OFFSET`, `V4L2_CID_XILINX_BASE`, and a range of `V4L2_CID_XILINX_TPG_*` controls for cross hairs, moving box, color mask, stuck pixel, noise, motion, zplate, box size/color, and thresholds.

## Control flow
User space queries or sets these V4L2 controls through standard V4L2 control ioctls on a device that advertises the Xilinx TPG control class/range.

## Dependencies
Includes `linux/v4l2-controls.h` for the base V4L2 control ID space.

## Integration points
Used by Xilinx video pipeline drivers, media-controller applications, test-pattern configuration tools, and V4L2 compliance tests.

## Risks
Control ID collisions or renumbering would break user-space media tools. Devices must validate ranges and only expose supported controls.

## Test/build signals
Signals include V4L2 control enumeration, get/set tests for each TPG control, media pipeline streaming with visible pattern changes, and v4l2-compliance coverage.
