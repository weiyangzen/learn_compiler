# Research: sources/llvm-project/lld/test/ELF/comdat.s

## Purpose
Validates basic ELF COMDAT selection in shared links and its interaction with garbage collection and `--force-group-allocation`.

## Important APIs/Data Structures
Uses `.section .text2,"axG",@progbits,foo,comdat,unique,0`, a weak `zed` group in `.text3`, normal section `bar`, and dynamic symbol/call emission for `foo`.

## Control Flow
The test assembles this file and `Inputs/comdat.s`, links them as a shared object, disassembles to ensure only one COMDAT copy of `foo` is emitted, reads section/symbol metadata, compares forced group allocation output, then runs `--gc-sections --print-gc-sections` to check discarded section diagnostics.

## Dependencies
Requires x86 and LLVM lit tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `cmp`, and `FileCheck`; external dependency is `Inputs/comdat.s`.

## Integration Points
Covers lld's COMDAT resolver, shared-library symbol preemption path, PLT call generation, group allocation option, and GC logging.

## Risks
Regressions can duplicate `nop` bodies, omit weak COMDAT sections, alter PLT lowering, or destabilize GC diagnostic output.

## Test/Build Signals
Expected signals are a single `foo` body in `.text2`, `bar` calling `foo@plt`, `.text2`/`.text3` retained as alloc-exec sections, and four printed GC removals in the checked order.
