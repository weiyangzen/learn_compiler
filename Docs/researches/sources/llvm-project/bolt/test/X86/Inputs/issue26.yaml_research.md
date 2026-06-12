# Research: sources/llvm-project/bolt/test/X86/Inputs/issue26.yaml

## Purpose
This YAML fixture models a compact executable for a BOLT issue around function boundary discovery, relocations, and overlapping nearby code symbols.

## Important APIs/Data Structures
The object is an x86-64 `ET_EXEC` with entry `0x4004FA`. Sections include `.text`, an empty `.rela.text`, `.rodata`, and `.dynamic`. Symbols define global functions `FUNC` at `0x4004F0`, `main` at `0x4004FA`, and `XYZ` at `0x4004CD`; dynamic symbol `mydata` points into `.rodata`.

## Control Flow
Machine code is stored as `.text` content. The symbol layout places `XYZ` before `FUNC` and `main`, with `FUNC` ending exactly where `main` starts. This arrangement is intended to exercise BOLT's ability to split or preserve adjacent functions correctly.

## Dependencies
The fixture depends on LLVM ELF YAML tooling, x86-64 instruction decoding, and BOLT's symbol-table-driven function discovery. It also relies on program headers including `PT_PHDR`, `PT_LOAD`, and `PT_DYNAMIC`.

## Integration Points
BOLT integrates this file at binary loading, relocation scanning, and function boundary inference. The empty `.rela.text` section is still present, so code paths that expect relocation sections must tolerate zero relocation entries.

## Risks
Incorrect function-size handling can merge `FUNC` and `main` or drop `XYZ`. The dynamic symbol at a low `.rodata` address can also trigger incorrect assumptions about address ranges and section containment.

## Test/Build Signals
The expected signals are successful YAML-to-ELF materialization, discovery of all three function symbols with their encoded sizes, and no crash or misclassification from the empty relocation section.
