# Research: sources/gcc/libstdc++-v3/config/os/aix/ctype_base.h

## Purpose
Defines the AIX-specific `ctype_base` mask layout used by libstdc++ narrow classification.

## Important APIs/Data Structures
- `mask` is `unsigned int`, with categories mapped to `_ISUPPER`, `_ISLOWER`, `_ISALPHA`, `_ISDIGIT`, `_ISXDIGIT`, `_ISSPACE`, `_ISPRINT`, `_ISCNTRL`, `_ISPUNCT`, and `_ISBLANK`.
- `__to_type` is `const int*`.

## Control Flow
- Compile-time only; composite masks such as `graph` and `alnum` are assembled from libc bits.

## Dependencies
- Depends on AIX `<ctype.h>` mask macros.

## Integration Points
- Paired with the AIX configure and inline files, which assume this exact mask ABI.

## Risks
- If AIX libc changes these bits, parsing and formatted I/O classification drift silently.

## Test/Build Signals
- Build-time validation is mainly header compatibility; runtime validation comes from classification tests.
