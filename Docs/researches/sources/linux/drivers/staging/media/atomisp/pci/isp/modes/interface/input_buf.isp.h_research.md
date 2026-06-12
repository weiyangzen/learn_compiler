# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/modes/interface/input_buf.isp.h

## Purpose
Defines ISP input buffer dimensions and continuous-capture placement constants.

## Important APIs/Data Structures
Macros include `INPUT_BUF_HEIGHT`, `INPUT_BUF_LINES`, `ENABLE_CONTINUOUS`, `EXTRA_INPUT_VECTORS`, `MAX_VECTORS_PER_INPUT_LINE_CONT`, and fixed `INPUT_BUF_ADDR`.

## Control Flow
No executable flow. The macros determine compile-time buffer sizing and addressing.

## Dependencies
Includes Linux math helpers and `sh_css_defs.h` for `SH_CSS_MAX_SENSOR_WIDTH`, `ISP_NWAY`, and binary-mode compatibility.

## Integration Points
Used by ISP mode code that allocates or addresses input buffers, especially continuous capture where SP expects a fixed VMEM address.

## Risks
Continuous mode requires fixed size and address across binaries; changing these constants can break SP/ISP assumptions. Sensor width and vector rounding determine memory footprint.

## Test/Build Signals
Build catches missing macro definitions. Runtime continuous-capture tests should validate stable input buffering and no address conflicts.
