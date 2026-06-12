# Research: sources/gcc/libstdc++-v3/config/os/mingw32/ctype_base.h

## Purpose
Defines a libstdc++-specific synthetic `ctype_base` mask layout for MinGW32 because the CRT-native ctype masks do not match C++ locale requirements.

## Important APIs/Data Structures
- `mask` is `unsigned short`, with synthetic bit positions for all standard categories.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on libstdc++ locale code rather than CRT ctype masks.

## Integration Points
- Used by the explicit 256-entry classic table in the matching configure file.

## Risks
- The synthetic mask layout must stay synchronized with that explicit table.

## Test/Build Signals
- Validation should focus on C++-expected `print`, `graph`, and `alpha` semantics.
