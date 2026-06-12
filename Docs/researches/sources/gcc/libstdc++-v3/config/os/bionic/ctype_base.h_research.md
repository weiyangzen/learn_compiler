# Research: sources/gcc/libstdc++-v3/config/os/bionic/ctype_base.h

## Purpose
Defines the Bionic-specific `ctype_base` masks used by libstdc++ on Android.

## Important APIs/Data Structures
- `mask` is `char`, and categories are built from compact Bionic `_U/_L/_N/_P/_B/...` bits.
- Composite `print`, `graph`, `alpha`, `xdigit`, and `alnum` are encoded here.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on Android Bionic `<ctype.h>` bit definitions.

## Integration Points
- Supplies the mask ABI consumed by the Bionic configure and inline files.

## Risks
- Compact `char` masks and composite categories make drift easy if Bionic changes internals.

## Test/Build Signals
- Classification tests should focus on composite classes such as `print`, `graph`, and `blank`.
