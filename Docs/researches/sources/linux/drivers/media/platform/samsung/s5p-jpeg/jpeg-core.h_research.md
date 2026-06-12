# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.h

## Purpose
This header defines the shared data model for the Samsung JPEG mem2mem driver and its hardware helper files.

## Important APIs/Data Structures
It defines driver name, clock count, compression quality range, RGB/YCbCr coefficients, format flags, encode/decode constants, subsampling constants, version enum, Exynos4 IRQ result enum, context state enum, and structs `s5p_jpeg`, `s5p_jpeg_variant`, `s5p_jpeg_fmt`, `s5p_jpeg_marker`, `s5p_jpeg_q_data`, `s5p_jpeg_ctx`, `s5p_jpeg_buffer`, and `s5p_jpeg_addr`.

## Control Flow
The header has no executable flow. It shapes the control flow by encoding per-device variant callbacks, per-context mode/state, and queue data that `jpeg-core.c` and helper files exchange.

## Dependencies
It includes Linux interrupt support and V4L2 device, file-handle, control, and JPEG/media definitions. Hardware helper headers rely on `struct s5p_jpeg_addr` and quality enums declared here.

## Integration Points
`jpeg-core.c` fills and consumes these structs. `jpeg-hw-exynos4.c`, `jpeg-hw-exynos3250.c`, and `jpeg-hw-s5p.c` use the shared mode constants, address struct, and quality enum to implement register APIs.

## Risks
Format flags must remain synchronized with `sjpeg_formats[]` and variant `fmt_ver_flag` values. The `s5p_jpeg_variant` callback table controls which IRQ and `device_run` implementation is used, so mismatches can route jobs to incompatible registers.

## Test/Build Signals
The header is validated by compiling all JPEG objects. Runtime validation is indirect through correct variant selection, queue setup, controls, and hardware helper calls.
