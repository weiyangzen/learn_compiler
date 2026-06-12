# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/conn.h

## Purpose
This VBIOS parser header declares helpers for connector table entries and DCB connector type decoding. It describes the small parsed record structures returned by the parser and the table/entry lookup routines used by Nouveau BIOS consumers.

## Important APIs/Data Structures
- Data structures: `nvbios_connT`, `nvkm_bios`, `nvbios_connE`.
- Enums: `dcb_connector_type`, `comment`.
- Functions/prototypes: `nvbios_connTe`, `nvbios_connTp`, `nvbios_connEe`, `nvbios_connEp`.
- Macros/constants: `__NVBIOS_CONN_H__`.

## Control Flow
The header itself has no executable flow; it defines parser entry points that locate table headers/pointers, iterate entries. Callers pass an `nvkm_bios` plus table indices or offsets, receive compact record structs, and then feed those decoded values into display, memory, power, thermal, or firmware setup paths.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by the BIOS subdevice and the consumers of decoded VBIOS data. Display routing, clock setup, memory timing, thermal/fan control, voltage policy, and firmware bootstrap code call these helpers instead of open-coding offsets for connector table entries and DCB connector type decoding.

## Risks
Risks center on versioned VBIOS data. Incorrect offset, stride, version, or count handling in implementations of these prototypes can misconfigure hardware. Because the structs are compact parsed views of firmware tables, adding fields or changing types can break downstream assumptions about connector table entries and DCB connector type decoding.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes from successful VBIOS parsing on affected boards and absence of table-version warnings or bad hardware configuration.
