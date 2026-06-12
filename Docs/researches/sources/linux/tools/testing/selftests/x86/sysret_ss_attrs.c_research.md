# Research: sources/linux/tools/testing/selftests/x86/sysret_ss_attrs.c

## Purpose
Checks that SYSRET returns with the expected stack-segment selector attributes visible in userspace.

## Important APIs/Data Structures
Contains a `main()` using mapped executable code/data, descriptor or selector inspection through inline assembly, and errno/reporting helpers.

## Control Flow
The test creates controlled memory, executes a syscall return path, reads SS attributes/selectors in userspace, and compares them with expected x86-64 SYSRET state.

## Dependencies
Uses `mmap`, signal/error helpers, x86 segment-register access, and syscall return semantics.

## Integration Points
Targets x86 kernel SYSRET segment restoration and ABI-visible SS attributes.

## Risks
Segment attributes are subtle across 32/64-bit mode and virtualization; compiler-generated prologue code must not disturb the measured state.

## Test/Build Signals
Success is normal exit after SS attributes match expected values; build requires x86 assembler support inside the C file.
