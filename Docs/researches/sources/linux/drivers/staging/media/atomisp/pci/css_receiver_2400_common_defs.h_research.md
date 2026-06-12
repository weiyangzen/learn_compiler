# Research: sources/linux/drivers/staging/media/atomisp/pci/css_receiver_2400_common_defs.h

## Purpose
Provides common CSS receiver/MIPI backend data-format and packet bitfield constants shared with 2400-era receiver code.

## Important APIs/Data Structures
Defines CSI-2 data format ids, format type ids, repeat patterns, compression fields, packet header fields, payload field widths, and custom backend decoder bitfields.

## Control Flow
No executable flow. It is a protocol/register constant header.

## Dependencies
Self-contained; it also defines `_mipi_backend_common_defs_h_`, indicating overlap with the 2401 MIPI backend common definitions.

## Integration Points
Used by receiver/backend register packing and packet decoding paths that need common data type ids and field positions.

## Risks
Duplicated constants with 2401 headers can drift. Comments show some RAW12/RAW18 uncertainty, so receiver format additions need hardware validation.

## Test/Build Signals
Build validates macro references. Runtime signal is correct packet decoding across RAW/YUV/RGB/embedded and user-defined data types.
