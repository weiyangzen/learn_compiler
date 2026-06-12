# Research: sources/llvm-project/libc/src/__support/OSUtil/io.h

## Purpose
Selects the platform-specific `write_to_stderr` implementation.

## Important APIs/Data Structures
This header does not define its own API directly; it includes the selected platform `io.h` based on architecture and OS macros.

## Control Flow
Preprocessor branches choose GPU, Apple, Linux, Fuchsia, Windows, FreeBSD, ELF baremetal, or UEFI I/O headers.

## Dependencies
It depends on architecture property macros and the selected platform header.

## Integration Points
All libc support code can include this common header and get the right stderr implementation for the target.

## Risks
Selection is macro-order dependent: GPU takes precedence over OS macros, and generic `__ELF__` falls back to baremetal. Unsupported platforms may include nothing and leave `write_to_stderr` undeclared.

## Test/Build Signals
Build matrix tests should include every platform branch and confirm the selected header exports `write_to_stderr`.
