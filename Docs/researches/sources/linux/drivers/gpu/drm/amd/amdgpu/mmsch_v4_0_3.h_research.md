# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmsch_v4_0_3.h

## Purpose
This header defines a specialized MMSCH 4.0.3 initialization header layout for one VCN block and two groups of MJPEG decoder table entries.

## Important APIs/Data Structures
It includes `amdgpu_vcn.h` and `mmsch_v4_0.h`, then defines `struct mmsch_v4_0_3_init_header` with `version`, `total_size`, one `vcn0` table-info entry, and two arrays `mjpegdec0[4]` and `mjpegdec1[4]` using `struct mmsch_v4_0_table_info`.

## Control Flow
There is no executable logic. The structure is populated by callers and interpreted by MMSCH firmware or setup code.

## Dependencies
This header depends on `mmsch_v4_0.h` for `struct mmsch_v4_0_table_info` and shared command ABI definitions. It also includes `amdgpu_vcn.h`.

## Integration Points
It is used by media initialization paths for hardware that needs the 4.0.3 table organization, especially multiple MJPEG decoder tables in addition to VCN.

## Risks
The structure layout is firmware-facing. Incorrect array sizes, total size, or offsets will cause firmware to read the wrong command streams. Because it builds on v4.0 table info, any ABI change in `mmsch_v4_0.h` affects this header.

## Test/Build Signals
Compile-time validation ensures `mmsch_v4_0_table_info` is visible. Runtime signals include MMSCH firmware successfully initializing `vcn0` and all populated MJPEG decoder table entries for 4.0.3 hardware.
