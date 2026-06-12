# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmsch_v5_0.h

## Purpose
This header defines the MMSCH 5.0 media scheduler initialization table ABI and command insertion macros.

## Important APIs/Data Structures
It defines version 5.0, ring-buffer flags, VF engine pass status, mailbox response values, command type enum, `mmsch_v5_0_table_info`, and `mmsch_v5_0_init_header`. The v5 init header contains one `vcn0` table and two arrays of five MJPEG decoder entries: `mjpegdec0[5]` and `mjpegdec1[5]`. Command structs match prior versions for direct write, direct read-modify-write, direct polling, indirect write, and end.

## Control Flow
The insertion macros fill caller-local command structs, copy them to `table_loc`, advance the pointer by dword count, and update `table_size`. Execution is deferred to MMSCH firmware.

## Dependencies
The header includes `amdgpu_vcn.h` and assumes `memcpy()` and fixed-width integer types are available. Macro callers must provide the expected local variables and command struct instances.

## Integration Points
AMDGPU media initialization for MMSCH 5.0 hardware uses these definitions to build command tables for VCN and MJPEG decoder engines. VF mailbox constants integrate with virtualization flows reporting command and context setup state.

## Risks
The v5 layout increases MJPEG decoder array size to five per group, so callers must compute offsets and `total_size` for this layout rather than reusing v4.0.3 assumptions. Macros lack bounds checking and depend on fragile local names. Firmware ABI compatibility depends on packed bitfield layout and command sizes.

## Test/Build Signals
Compile-time signals include successful use by MMSCH 5.0 table builders. Runtime signals include firmware accepting the v5 header, correct per-engine `init_status`, and expected VF mailbox responses.
