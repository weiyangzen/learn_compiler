# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5.h

## Purpose
This header declares the low-level Wave5 back-end interface used by the mid-level API. It also defines hardware-oriented constants for subsampled buffer sizing, bitstream options, endianness, write-to-linear packing, and rotation/mirroring modes.

## Important APIs/Data Structures
Macros include `WAVE5_SUBSAMPLED_ONE_SIZE()`, `WAVE5_SUBSAMPLED_ONE_SIZE_AVC()`, bitstream option flags, fixed big-endian register settings, WTL packing constants, and PRP rotation/mirror values. Declared functions cover VPU initialization, sleep/wake, reset, product/version query, decoder parameter setup, decode commands/results, encoder parameter setup, encode commands/results, framebuffer registration, interrupt clearing, read-pointer handling, and open-parameter validation.

## Control Flow
This header has no direct execution, but it defines the call boundary below `wave5-vpuapi.c`. The expected flow is: platform code initializes firmware, front ends open instances and build parameters, sequence init retrieves firmware requirements, framebuffers are registered, encode/decode commands run, result queries collect output info, and finish-sequence closes the instance.

## Dependencies
It depends on types from `wave5-vpuapi.h`, including `struct vpu_device`, `struct vpu_instance`, `struct dec_open_param`, `struct enc_open_param`, `struct frame_buffer`, and result structures. The low-level definitions are implemented outside the listed files, but the listed files reveal their usage contract.

## Integration Points
`wave5-vpu.c` calls initialization, product, version, sleep/wake, and reset paths through this interface. `wave5-vpuapi.c` wraps nearly every declared decoder/encoder function while holding `hw_lock`. `wave5-vpu-enc.c` indirectly depends on these declarations through the shared API calls it invokes.

## Risks
This header is a firmware ABI boundary. Buffer sizing, endianness constants, and rotation/mirror encodings must match hardware. Since implementation is elsewhere, callers in the listed files rely on these functions to report firmware busy/error states consistently and to honor locking assumptions imposed by `wave5-vpuapi.c`.

## Test/Build Signals
Build success requires matching definitions for all prototypes. Runtime validation includes successful firmware initialization, correct sequence information, valid encoded/decoded outputs, and successful reset/sleep/wake behavior under runtime PM.
