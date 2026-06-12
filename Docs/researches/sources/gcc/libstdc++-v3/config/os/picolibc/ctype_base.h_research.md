# Research: sources/gcc/libstdc++-v3/config/os/picolibc/ctype_base.h

## Purpose
Defines the picolibc `ctype_base` masks from `__CTYPE_*` constants.

## Important APIs/Data Structures
- `mask` is `short`, with categories mapped from `__CTYPE_UPPER`, `__CTYPE_LOWER`, `__CTYPE_DIGIT`, `__CTYPE_HEX`, `__CTYPE_SPACE`, `__CTYPE_BLANK`, `__CTYPE_CNTRL`, and `__CTYPE_PUNCT`.
- `blank` includes `__CTYPE_TAB` in C++11-and-later mode.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on picolibc ctype constants.

## Integration Points
- Supplies the mask ABI consumed by the picolibc configure file.

## Risks
- The explicit `blank` policy and compact mask width are the main backend-specific sensitivities.

## Test/Build Signals
- Validation should emphasize `blank` and `print` composition.
