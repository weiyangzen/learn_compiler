# Research: sources/linux/drivers/infiniband/hw/efa/efa_common_defs.h

## Purpose
This small shared-definition header provides EFA common spec version constants, bitfield access helpers, and a common 64-bit DMA address split representation used by generated or hardware-facing EFA structures.

## Important APIs/Data Structures
- `EFA_COMMON_SPEC_VERSION_MAJOR` and `EFA_COMMON_SPEC_VERSION_MINOR` identify the EFA common spec version reported in host-info setup.
- `EFA_GET(ptr, mask)` wraps `FIELD_GET(mask##_MASK, *(ptr))` for generated mask naming.
- `EFA_SET(ptr, mask, value)` updates a bitfield in place using `FIELD_PREP()` and the generated `*_MASK` symbol.
- `struct efa_common_mem_addr` holds a split low/high 64-bit memory address.

## Control Flow
There is no runtime control flow. The macros are expanded at call sites to pack and unpack register, descriptor, command, and completion bitfields.

## Dependencies
- Depends on `<linux/bitfield.h>` for `FIELD_GET()` and `FIELD_PREP()`.
- Used by EFA admin, IO, and register definitions and by source files that manipulate generated masks.

## Integration Points
- `efa_main.c` uses the spec version constants and `EFA_SET()` when filling host-info fields.
- `efa_com_cmd.c` and `efa_verbs.c` use the bitfield helpers to prepare admin commands and decode responses/completions.
- The memory address struct aligns conceptually with DMA address split fields in admin descriptors.

## Risks
- The helpers assume every passed symbolic mask has a corresponding `*_MASK` definition; typo errors become compile failures.
- `EFA_SET()` evaluates and mutates the pointed storage, so callers must pass a real lvalue pointer to the containing scalar field.
- Incorrect endian handling at call sites would not be fixed by these helpers; they operate on host scalar values.

## Test/Build Signals
- Build failures catch missing mask symbols and incompatible pointer types.
- Runtime evidence is indirect: successful admin command submission and descriptor parsing depend on these helpers producing correct packed fields.
