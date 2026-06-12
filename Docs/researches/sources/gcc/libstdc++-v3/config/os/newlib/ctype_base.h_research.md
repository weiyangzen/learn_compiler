# Research: sources/gcc/libstdc++-v3/config/os/newlib/ctype_base.h

## Purpose
Defines the narrow-character `ctype_base` mask mapping for newlib using compact `_U/_L/_N/...` bits.

## Important APIs/Data Structures
- `mask` is `char`, and composite categories such as `alpha`, `xdigit`, `print`, `graph`, `alnum`, and `blank` are built from newlib bits.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on newlib ctype macros.

## Integration Points
- Supplies the mask ABI used by the narrow configure/inline files and the wide-character locale backend in `config/locale/newlib/ctype_members.cc`.

## Risks
- Compact masks and composite categories must stay aligned with both the narrow table and wide-character translation logic.

## Test/Build Signals
- Composite-class and blank-handling tests are the best validation.
