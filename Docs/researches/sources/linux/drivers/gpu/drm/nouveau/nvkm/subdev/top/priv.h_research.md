# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/top/priv.h

## Purpose
Defines the private TOP parse callback and constructor helper interface.

## Important APIs and Data Structures
- Macros/constants: `__NVKM_TOP_PRIV_H__`, `nvkm_top`.
- Struct types referenced or declared: `nvkm_top`, `nvkm_top_func`, `nvkm_device`, `nvkm_top_device`.
- Function declarations/entry contracts are provided through the private subsystem header text.

## Control Flow
- This header is primarily a compile-time contract: included C files consume the function-table types, helper declarations, macros, and register constants it defines.
- There is no runtime branch body here; control flow is indirect through callbacks or constants declared in the header.

## Dependencies
- Includes visible in this file: `subdev/top.h`.
- Depends on TOP device descriptors and register reads that expose per-engine reset, interrupt, fault, and address metadata.

## Integration Points
- Integrates with engine discovery by publishing TOP-derived addresses, reset IDs, interrupt masks, and fault IDs to other Nouveau subsystems.
- Generation parsers feed a common device list queried later by subsystem constructors.

## Risks
- TOP parsing drives engine discovery; an incorrect type/instance/reset/fault mapping can misconfigure unrelated Nouveau subdevices later.
- Unknown table encodings need conservative handling because parser mistakes pollute the shared device list.

## Test and Build Signals
- Build signal is successful compilation of all listed source files that include or rely on this private contract.
- Interface signal is that callback-table initializers still match the declared structure fields.
