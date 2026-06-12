# Research: sources/llvm-project/libcxx/utils/symcheck-blacklists/osx_blacklist.txt

## Purpose
Suppresses Darwin/Mach-O symbol patterns that are not intended libc++ ABI surface during symbol checks.

## Important APIs/Data Structures
The file lists regex-like mangled symbol prefixes with comments. It mirrors the Linux blacklist but uses Mach-O style leading underscores, including guard variables, vtables, VTTs, thunks, typeinfo/typeinfo names for internal types, and hidden/SSO allocator implementation details.

## Control Flow
There is no executable flow. The sym-check utility layer applies these patterns while classifying or filtering symbols.

## Dependencies
Depends on Darwin symbol spelling and Itanium-style C++ mangling with the platform's leading underscore convention.

## Integration Points
Used by libc++ ABI tooling on Apple platforms and by `sym_diff.py`-style comparisons.

## Risks
Pattern drift can either hide ABI regressions or report noisy internal symbols. The entries assume current internal namespace spelling and allocator names.

## Test/Build Signals
Correct behavior is visible through cleaner ABI diff reports on Darwin targets. No standalone build step is tied to the file.
