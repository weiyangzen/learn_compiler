# Research: sources/gcc/libstdc++-v3/config/os/bsd/dragonfly/ctype_base.h

## Purpose
Defines DragonFly BSD `ctype_base` masks using `_CTYPE_*` rune bits.

## Important APIs/Data Structures
- `mask` is `unsigned long`, with categories mapped directly to DragonFly `_CTYPE_*` constants.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on DragonFly ctype/rune definitions.

## Integration Points
- Supplies the mask ABI used by the DragonFly configure and inline files.

## Risks
- Mask drift would corrupt all classification operations.

## Test/Build Signals
- Classification tests validate the rune mapping indirectly.
