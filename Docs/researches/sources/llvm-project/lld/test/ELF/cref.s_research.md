# Research: sources/llvm-project/lld/test/ELF/cref.s

## Purpose
Tests `--cref` cross-reference table generation to stdout and map files, including object, shared object, archive, linker script, and `--defsym` symbols.

## Important APIs/Data Structures
Uses symbols `foo`, `bar`, `zed`, `_start`, `baz`, `discarded`, linker-script `abs1`, command-line `abs2`, archive members, and GC-discarded text.

## Control Flow
Several temporary objects, an archive, a shared object, and a linker script are built. Linking with `--gc-sections --cref` checks stdout formatting, while `-Map --cref` checks map-file placement after internal sections.

## Dependencies
Requires x86, `llvm-mc`, `llvm-ar`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's symbol reference tracking, archive/member attribution, script symbol integration, defsym origin labels, GC filtering, and map writer.

## Risks
Cref output is formatting-sensitive and can accidentally include discarded symbols or omit non-object symbol origins.

## Test/Build Signals
The cross reference table lists each symbol with defining/referencing files in checked order, excludes `discarded`, and appears after a blank line in map output.
