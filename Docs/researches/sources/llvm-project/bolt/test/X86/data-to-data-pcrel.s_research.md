# Research: sources/llvm-project/bolt/test/X86/data-to-data-pcrel.s

## Purpose
This test ensures BOLT strict relocation handling succeeds in the presence of unaccounted PC-relative relocations between data sections.

## Important APIs/Data Structures
The file defines `_start`, a `.data` symbol `var`, and `.rodata` entries `var_offset64`, `var_offset32`, and `var_offset16` encoded as `var-.`.

## Control Flow
Runtime control flow is trivial: `_start` returns, with a later `call exit` included to create a relocation against `.text`.

## Dependencies
The test depends on `llvm-mc`, `llvm-strip`, `ld.lld`, `llvm-readelf`, `llvm-bolt --strict --relocs`, and `FileCheck`.

## Integration Points
It targets BOLT relocation scanning where data-to-data PC-relative relocations exist but are not necessarily tied to code rewriting.

## Risks
Strict mode could reject valid binaries if it treats these data relocations as missing code metadata. Width-specific PC-relative relocations also need correct type recognition.

## Test/Build Signals
`llvm-readelf -Wr` must show `R_X86_64_PC64`, `R_X86_64_PC32`, and `R_X86_64_PC16` in `.rela.rodata`, and BOLT strict mode must complete.

