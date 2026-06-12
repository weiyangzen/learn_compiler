# Research: sources/linux/arch/x86/lib/strstr_32.c

## Purpose
Implements the 32-bit x86 architecture-specific `strstr()` routine in inline assembly.

## Important APIs/Data Structures
The only public API is `char *strstr(const char *cs, const char *ct)`, exported with `EXPORT_SYMBOL()`. Internally it uses register state rather than auxiliary data structures.

## Control Flow
The function first scans the needle to determine its effective length, with the empty-string case handled naturally by the length logic. It then iterates over the haystack, comparing the candidate window with `repe cmpsb`; on mismatch it advances one byte and retries until either a match is found or the source terminator is reached.

## Dependencies
Depends on `<linux/string.h>` and `<linux/export.h>`. The implementation assumes 32-bit calling and register conventions.

## Integration Points
Acts as the architecture-provided `strstr()` for 32-bit x86 builds, so callers use the generic function name. Because it is exported, modules can also bind to this implementation.

## Risks
The routine is compact but opaque. Any mistake in the empty-needle handling, `%esi/%edi/%ecx` setup, or termination condition would produce broad string-search misbehavior across the architecture.

## Test/Build Signals
No tests are embedded. The only explicit build/integration signal is `EXPORT_SYMBOL(strstr)`, confirming it is intended as the canonical arch implementation.
