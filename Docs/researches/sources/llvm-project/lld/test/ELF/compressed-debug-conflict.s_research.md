# Research: sources/llvm-project/lld/test/ELF/compressed-debug-conflict.s

## Purpose
Ensures duplicate-symbol diagnostics can still recover source locations from zlib-compressed `.debug_line` input.

## Important APIs/Data Structures
Assembles i686 code with `-compress-debug-sections=zlib`, creates DWARF `.debug_abbrev`, `.debug_info`, and compressed `.debug_line`, and defines duplicate `main` by linking the object twice.

## Control Flow
The test first confirms the object's `.debug_line` has `SHF_COMPRESSED`, then performs a failing duplicate link. FileCheck validates both duplicate definitions report `reduced.c:2` from compressed debug data.

## Dependencies
Requires x86 and zlib plus `llvm-mc`, `llvm-readobj`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers compressed debug input decompression in the diagnostic subsystem, duplicate symbol reporting, and line-table parsing.

## Risks
If diagnostic code cannot decompress or parse the input line table, errors degrade to raw object offsets or crash during reporting.

## Test/Build Signals
`llvm-readobj` shows compressed `.debug_line`, and duplicate `main` errors include `reduced.c:2` for both definitions.
