# Research: sources/llvm-project/libcxx/utils/symcheck-blacklists/linux_blacklist.txt

## Purpose
Suppresses Linux symbol patterns that should not be treated as libc++ ABI surface during symbol checks.

## Important APIs/Data Structures
The file is a newline-delimited pattern list with comments. Patterns cover guard variables (`_ZGVNSt3__`), vtables (`_ZTV`), VTTs (`_ZTT`), virtual/non-virtual thunks, typeinfo/typeinfo names for internal `std::__1::__types`, and allocator implementation details.

## Control Flow
There is no executable flow. Symbol checking tools read patterns and apply them while filtering extracted symbol sets.

## Dependencies
Depends on Itanium C++ mangling conventions on ELF/Linux, where symbols do not have the Mach-O leading double underscore convention.

## Integration Points
Used with libc++ `sym_check` tooling and `sym_diff.py` workflows to reduce noise from implementation-only artifacts.

## Risks
Overbroad regexes could hide real ABI exposure. Underbroad patterns increase churn in ABI reports. The file assumes current namespace/mangling patterns.

## Test/Build Signals
Effects show up as missing suppressed entries in symbol-diff reports. There is no direct standalone test output.
