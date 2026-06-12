# Research: sources/llvm-project/bolt/test/X86/Inputs/issue20.yaml

## Purpose
This YAML fixture describes a synthetic x86-64 executable for an historical BOLT issue involving jump-table recognition and dynamic symbol/data interactions.

## Important APIs/Data Structures
The top-level object is `--- !ELF` with an `ELFCLASS64`, little-endian, `ET_EXEC`, `EM_X86_64` header and entry `0x4004CD`. Important sections are `.text`, `.rodata`, and `.dynamic`. Symbols include global function `main`, global data symbol `jumptbl` in `.rodata`, and dynamic symbol `mydata`.

## Control Flow
The control flow is encoded as raw `.text` bytes rather than assembly. The symbol table identifies `main` at `0x4004CD` with size `0x2A`; `.rodata` contains table-like addresses around `0x400590`, suggesting the executable exercises indirect branch or jump-table recovery.

## Dependencies
The fixture depends on LLVM YAML2OBJ-style ELF parsing and x86-64 decoding by downstream tests. It includes a `.dynamic` section and program headers but is intentionally minimal compared with a full linked executable.

## Integration Points
BOLT consumes this object through ELF loading, section mapping, symbol discovery, dynamic symbol handling, and jump-table detection. The `jumptbl` symbol is the central integration point for data-to-code reference reconstruction.

## Risks
Because code and tables are represented as hex bytes, any address-size or endianness mistake can silently change the decoded control flow. The dynamic `mydata` symbol points into `.rodata` at an address not otherwise modeled as a normal local object, which can expose assumptions about symbol ownership.

## Test/Build Signals
Useful signals are successful conversion from YAML to ELF, BOLT recognition of `main` and `jumptbl`, and stable handling of `.dynamic` plus the two load-oriented program headers.
