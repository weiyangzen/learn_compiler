# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2.h

## Purpose
This common pvrusb2 header defines the maximum number of tracked pvrusb2 instances.

## Important APIs/data structures
The sole exported macro is `PVR_NUM`, set to `20`. It bounds per-unit module parameter arrays such as V4L2 minor-number hints.

## Control flow
There is no executable control flow. Code includes this header to size arrays or validate pvrusb2 unit-number indexing.

## Dependencies
The header has no external includes and only provides an include guard plus the macro.

## Integration points
`pvrusb2-v4l2.c` uses `PVR_NUM` to size `video_nr`, `radio_nr`, and `vbi_nr` module parameter arrays and to validate unit-number lookups.

## Risks
Increasing or decreasing `PVR_NUM` changes module-parameter array capacity. The file comment notes that too small a value prevents IDs and per-unit parameters for additional devices but should not otherwise impair operation.

## Test/build signals
Compile-time array sizing is the main build signal. Runtime validation is that devices beyond the tracked range still function without deterministic module-parameter minor assignments.
