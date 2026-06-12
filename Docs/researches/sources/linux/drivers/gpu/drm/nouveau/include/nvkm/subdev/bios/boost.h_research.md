# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/boost.h

## Purpose
This VBIOS parser header declares helpers for boost-clock table entries and per-state boost subrecords. It describes the small parsed record structures returned by the parser and the table/entry lookup routines used by Nouveau BIOS consumers.

## Important APIs/Data Structures
- Data structures: `nvkm_bios`, `nvbios_boostE`, `nvbios_boostS`.
- Functions/prototypes: `nvbios_boostTe`, `nvbios_boostEe`, `nvbios_boostEp`, `nvbios_boostEm`, `nvbios_boostSe`, `nvbios_boostSp`.
- Macros/constants: `__NVBIOS_BOOST_H__`.

## Control Flow
The header itself has no executable flow; it defines parser entry points that locate table headers/pointers, iterate entries. Callers pass an `nvkm_bios` plus table indices or offsets, receive compact record structs, and then feed those decoded values into display, memory, power, thermal, or firmware setup paths.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by the BIOS subdevice and the consumers of decoded VBIOS data. Display routing, clock setup, memory timing, thermal/fan control, voltage policy, and firmware bootstrap code call these helpers instead of open-coding offsets for boost-clock table entries and per-state boost subrecords.

## Risks
Risks center on versioned VBIOS data. Incorrect offset, stride, version, or count handling in implementations of these prototypes can misconfigure hardware. Because the structs are compact parsed views of firmware tables, adding fields or changing types can break downstream assumptions about boost-clock table entries and per-state boost subrecords.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes from successful VBIOS parsing on affected boards and absence of table-version warnings or bad hardware configuration.
