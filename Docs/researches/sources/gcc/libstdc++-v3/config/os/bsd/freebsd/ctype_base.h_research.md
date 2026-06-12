# Research: sources/gcc/libstdc++-v3/config/os/bsd/freebsd/ctype_base.h

## Purpose
Defines FreeBSD-specific `ctype_base` masks, with compatibility for both older `_U/_L/...` macros and newer `_CTYPE_*` macros.

## Important APIs/Data Structures
- `mask` is `unsigned long`.
- A preprocessor branch selects either modern `_CTYPE_*` names or older BSD-style names.
- `blank` and composite masks are defined in both branches.

## Control Flow
- The only control flow is preprocessor selection between old and new header layouts.

## Dependencies
- Depends on FreeBSD `<ctype.h>` macro layout.

## Integration Points
- Lets one backend support multiple FreeBSD header generations.

## Risks
- The dual-branch support is easy to regress during cleanup.

## Test/Build Signals
- Build coverage should include both legacy and modern FreeBSD header environments.
