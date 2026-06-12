# Research: sources/linux/tools/testing/selftests/bpf/sdt-config.h

## Purpose
This generated configuration header tells `sdt.h` whether the assembler supports section autogroup syntax using `?` in `.pushsection` directives.

## Important APIs/Data Structures
It defines `_SDT_ASM_SECTION_AUTOGROUP_SUPPORT` to `1`. There are no functions or data structures.

## Control Flow
There is no runtime control flow. The macro is consumed by preprocessor branches in `sdt.h`.

## Dependencies
It depends on configure-time assembler feature detection. The comment indicates it is generated from `sdt-config.h.in`.

## Integration Points
`sdt.h` includes or relies on this macro to decide note-section assembly syntax for SystemTap static probe notes.

## Risks
If the macro value does not match the assembler actually used for the build, SDT note emission can fail or produce incorrect sections.

## Test/Build Signals
The build signal is successful compilation of sources including `sdt.h`. There is no standalone runtime test.
