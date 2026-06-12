# Research: sources/gcc/libstdc++-v3/config/os/bsd/openbsd/ctype_base.h

## Purpose
Defines OpenBSD-specific `ctype_base` masks using compact `_U/_L/_N/...` bits.

## Important APIs/Data Structures
- `__to_type` is `const short*`, `mask` is `char`, and composite classes such as `alpha`, `xdigit`, `print`, `graph`, and `alnum` are assembled from compact libc bits.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on OpenBSD ctype macros.

## Integration Points
- Supplies the mask ABI for the OpenBSD configure and inline files.

## Risks
- Compact `char` masks reduce space but leave less room for change, so composite definitions must stay aligned with libc semantics.

## Test/Build Signals
- Classification tests should focus on composite categories and blank handling.
