# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2401_input_system_local.h

## Purpose
Defines local ISP2401 MIPI data-type constants and compressor context sizing.

## Important APIs/Data Structures
`enum mipi_format_2401_t` maps short packets, embedded data, YUV, RGB, RAW, and custom MIPI data types to their wire-format values. `N_MIPI_FORMAT_CUSTOM` and `N_MIPI_COMPRESSOR_CONTEXT` size compressor configuration state.

## Control Flow
No executable flow. Values are used to program or compare CSI RX packet types.

## Dependencies
Includes CSI RX, pixel generator, stream2mmio, and IRQ headers for related IDs and channel counts.

## Integration Points
Used by 2401 input-system configuration when selecting packet types and compression contexts.

## Risks
Numeric enum values must match MIPI CSI-2 data type encodings. RAW16/RAW18 are explicitly not supported in this header.

## Test/Build Signals
Compile validates dependent constants. Hardware tests should verify packet routing for common RAW/YUV and embedded metadata types.
