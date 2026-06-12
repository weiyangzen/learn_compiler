# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/bmp.h

## Purpose
This VBIOS parser header declares helpers for legacy BMP BIOS layout helpers for old memory/init table pointers. It describes the small parsed record structures returned by the parser and the table/entry lookup routines used by Nouveau BIOS consumers.

## Important APIs/Data Structures
- Data structures: `nvkm_bios`.
- Functions/prototypes: `bmp_version`, `bmp_mem_init_table`, `bmp_sdr_seq_table`, `bmp_ddr_seq_table`.
- Macros/constants: `__NVBIOS_BMP_H__`.

## Control Flow
The header itself has no executable flow; it defines parser entry points that decode versioned BIOS records. Callers pass an `nvkm_bios` plus table indices or offsets, receive compact record structs, and then feed those decoded values into display, memory, power, thermal, or firmware setup paths.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by the BIOS subdevice and the consumers of decoded VBIOS data. Display routing, clock setup, memory timing, thermal/fan control, voltage policy, and firmware bootstrap code call these helpers instead of open-coding offsets for legacy BMP BIOS layout helpers for old memory/init table pointers.

## Risks
Risks center on versioned VBIOS data. Incorrect offset, stride, version, or count handling in implementations of these prototypes can misconfigure hardware. Because the structs are compact parsed views of firmware tables, adding fields or changing types can break downstream assumptions about legacy BMP BIOS layout helpers for old memory/init table pointers.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes from successful VBIOS parsing on affected boards and absence of table-version warnings or bad hardware configuration.
