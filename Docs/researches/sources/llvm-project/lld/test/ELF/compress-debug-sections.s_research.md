# Research: sources/llvm-project/lld/test/ELF/compress-debug-sections.s

## Purpose
Covers zlib compression of debug sections and the accepted option spelling for `--compress-debug-sections`.

## Important APIs/Data Structures
Defines merge-string `.debug_str` with repeated strings, uses lld `--compress-debug-sections=zlib` and the space-separated alias `--compress-debug-sections zlib`, and rejects `zlib-gabi`.

## Control Flow
The object is linked with zlib compression, inspected by `llvm-objdump`, `llvm-readobj`, and `llvm-dwarfdump`, then relinked with alias spelling. A negative link checks the unknown value diagnostic.

## Dependencies
Requires x86 and zlib plus `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readobj`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Exercises option parsing, debug section compression, `SHF_COMPRESSED` flag emission, and consumer decompression.

## Risks
Regressions can expose uncompressed payload bytes, drop merge-string semantics, or accept obsolete/incompatible option values.

## Test/Build Signals
Compressed `.debug_str` no longer visibly contains long `A` runs, has `SHF_COMPRESSED`, dwarfdump reads both strings, and `zlib-gabi` is rejected.
