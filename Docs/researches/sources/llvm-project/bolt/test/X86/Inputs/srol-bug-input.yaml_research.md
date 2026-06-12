# Research: sources/llvm-project/bolt/test/X86/Inputs/srol-bug-input.yaml

## Purpose
This YAML ELF fixture reproduces a bug around simplifying or recognizing memory operations against read-only data. It encodes an executable with a `myfunc` text section and a `mydata` object in `.rodata`.

## Important APIs/Data Structures
The document is `!ELF`, `ELFCLASS64`, `ET_EXEC`, with `.text`, `.rodata`, and `.dynamic` sections. Symbols include `myfunc` in `.text` and `mydata` in `.rodata`; `mydata` also appears as a dynamic symbol. The `.text` content includes several memory arithmetic, comparison, and test operations referring into the read-only region.

## Control Flow
Runtime control begins at `0x400000`, which is also the `myfunc` address. The encoded bytes form straight-line instruction sequences ending in `ret`; the fixture focuses on operand decoding and data-reference handling rather than complex branches.

## Dependencies
The file depends on LLVM `yaml2obj`, ELF64 section and symbol semantics, x86-64 instruction decoding, and BOLT's binary data/reference analysis. Dynamic metadata is present even though the core test is local text plus read-only data.

## Integration Points
This input integrates with BOLT's reader for YAML-generated ELF objects, read-only data symbol discovery, and simplification logic for loads or operations using `.rodata` references. The dynamic symbol for `mydata` checks symbol handling across static and dynamic tables.

## Risks
Incorrectly simplifying operations that reference `mydata` can change flags or arithmetic results. Confusing dynamic `mydata` with the local `.rodata` symbol can also lead to wrong relocation or symbol ownership decisions.

## Test/Build Signals
Signals include successful YAML materialization, BOLT discovering `myfunc` and `mydata`, and no crash or misdecode while processing the encoded memory-operation sequence.
