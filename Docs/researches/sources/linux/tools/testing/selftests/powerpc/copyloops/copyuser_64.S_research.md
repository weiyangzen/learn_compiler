# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/copyuser_64.S

## Purpose
Contains the baseline 64-bit PowerPC `__copy_tofrom_user_base` implementation imported for userspace validation.

## Important APIs/Data Structures
Exports `__copy_tofrom_user_base`, defines endian-specific shift macros, uses exception-table fixups, and honors `SELFTEST_CASE` to select code paths under the selftest build.

## Control Flow
The function handles alignment, word-sized copy loops, tail bytes, and exception recovery, returning the number of uncopied bytes on fault.

## Dependencies
Depends on export/processor/ppc_asm/asm-compat/feature-fixups headers and copyloops Makefile macros.

## Integration Points
Compiled into normal copy validators and exception validators as `test___copy_tofrom_user_base`.

## Risks
Subtle endian, alignment, and fixup behavior can regress without obvious compile errors. Userspace exception emulation depends on the harness recognizing generated exception-table entries.

## Test/Build Signals
Targets `copyuser_64_t*` and `copyuser_64_exc_t*` build from this file; runtime checks cover offsets, lengths, redzones, and fault return values.
