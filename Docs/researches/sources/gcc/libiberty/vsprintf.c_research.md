# Research: sources/gcc/libiberty/vsprintf.c

## Purpose
Provides a legacy fallback `vsprintf` for stdio implementations that can be driven through an in-memory `FILE` plus `_doprnt`.

## Important APIs/Data Structures
Sole API: `int vsprintf (char *buf, const char *format, va_list ap)`. Important local data is a stack `FILE` object configured for string output.

## Control Flow
When `_IOSTRG` and `_IOWRT` are defined, the function initializes a synthetic `FILE` structure to point at the caller buffer, invokes `_doprnt`, appends a terminating NUL with `putc`, and returns the `_doprnt` result. On hosts without those stdio internals the file contributes no implementation.

## Dependencies
Includes `ansidecl.h`, `stdarg.h`, and `stdio.h`, then depends on internal stdio fields like `_flag`, `_ptr`, and `_cnt` as well as `_doprnt`.

## Integration Points
This is the string-output member of the old-school `_doprnt` fallback family that also includes `vfprintf.c` and `vprintf.c`.

## Risks
The implementation is tightly coupled to traditional stdio internals and a hardcoded `_cnt` size of 12000, which is only acceptable because the caller is expected to provide a sufficiently large buffer and this path exists for niche legacy hosts. It is not a safe bounded formatter.

## Test/Build Signals
There is no in-file test harness. The `#if defined _IOSTRG && defined _IOWRT` guard is the clearest build signal that this is a conditional compatibility path.
