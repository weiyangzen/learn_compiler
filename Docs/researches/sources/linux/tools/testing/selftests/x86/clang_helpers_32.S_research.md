# Research: sources/linux/tools/testing/selftests/x86/clang_helpers_32.S

## Purpose
This assembly helper supplies 32-bit segment-prefix behavior that is awkward or unsupported in compiler inline assembly, especially under clang.

## Important APIs/Data Structures
It exports `dereference_seg_base`, which reads `mov %fs:(0), %eax` and returns.

## Control Flow
The function performs a single segment-relative load from offset zero in `%fs` and returns the loaded value to the caller.

## Dependencies
It depends on 32-bit x86 assembly syntax and a caller that has configured `%fs` to reference meaningful test memory.

## Integration Points
The x86 Makefile attaches this file to `fsgsbase_restore_32`. It complements the 64-bit helper file.

## Risks
Incorrect segment setup by the caller will cause faults or incorrect values; this file intentionally contains no guard logic.

## Test/Build Signals
Successful assembly and linkage expose `dereference_seg_base`. Runtime validation is performed by the C test that calls it.
