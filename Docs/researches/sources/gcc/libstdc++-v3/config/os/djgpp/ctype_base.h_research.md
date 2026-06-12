# Research: sources/gcc/libstdc++-v3/config/os/djgpp/ctype_base.h

## Purpose
Defines DJGPP-specific `ctype_base` masks in terms of `__dj_*` classification constants.

## Important APIs/Data Structures
- `mask` is `unsigned short`, `__to_type` is `unsigned char*`, and every category maps to a `__dj_` bit.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on DJGPP `__dj_` ctype constants.

## Integration Points
- Supplies the mask ABI for the DJGPP configure and inline files.

## Risks
- Mask drift from `__dj_ctype_flags` would corrupt classification.

## Test/Build Signals
- Validation should cover DOS-era character classes and high-bit bytes.
