# Research: sources/gcc/libstdc++-v3/config/os/gnu-linux/ctype_base.h

## Purpose
Defines GNU/Linux `ctype_base` masks directly in terms of glibc `_IS*` classification bits.

## Important APIs/Data Structures
- `mask` is `unsigned short`, and categories map straight to `_ISupper`, `_ISlower`, `_ISalpha`, `_ISdigit`, `_ISxdigit`, `_ISspace`, `_ISprint`, `_IScntrl`, `_ISpunct`, and `_ISblank`.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on glibc `<ctype.h>` internals.

## Integration Points
- Supplies the mask ABI consumed by the glibc table-backed configure and inline files.

## Risks
- The backend is tightly coupled to glibc’s internal bit layout.

## Test/Build Signals
- Locale-sensitive classification tests validate the mapping.
