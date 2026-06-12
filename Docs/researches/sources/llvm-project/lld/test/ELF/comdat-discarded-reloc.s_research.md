# Research: sources/llvm-project/lld/test/ELF/comdat-discarded-reloc.s

## Purpose
Regression test for relocations that refer to a COMDAT section discarded by group deduplication. It verifies that lld does not crash, warns for ordinary alloc/code relocations, and rewrites tolerated non-code debug/unwind relocations to `R_X86_64_NONE` in relocatable output.

## Important APIs/Data Structures
Uses ELF COMDAT groups (`SHF_GROUP`, `GRP_COMDAT`) with signature symbol `group`, x86-64 relocation records in `.rela.*`, and special sections `.eh_frame`, `.debug_foo`, and `.gcc_except_table` whose stale references are handled leniently.

## Control Flow
The file assembles one object and an input companion that supplies a competing group. It links once with `--gc-sections --noinhibit-exec` to prove no fatal crash, then links with `-r` to preserve relocation sections. `FileCheck` validates the single warning for `.text.bar2` and the sanitized relocation records.

## Dependencies
Requires x86 support plus `llvm-mc`, `ld.lld`, `llvm-readobj`, and `FileCheck`; it depends on `Inputs/comdat-discarded-reloc.s` for the prevailing COMDAT copy.

## Integration Points
Covers lld's section group resolver, discarded-section relocation diagnostics, relocatable-output relocation writer, and debug/unwind special-case policy.

## Risks
A regression can either over-warn for debug/unwind sections, leave relocations pointing at discarded section indexes, or crash while resolving a non-prevailing COMDAT reference.

## Test/Build Signals
Passing signals are a stable warning on `.text.bar1`, no additional warnings, and `.rela.eh_frame`, `.rela.debug_foo`, and `.rela.gcc_except_table` containing only `R_X86_64_NONE`.
