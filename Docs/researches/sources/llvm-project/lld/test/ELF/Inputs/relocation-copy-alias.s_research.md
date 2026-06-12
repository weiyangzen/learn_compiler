# Research: sources/llvm-project/lld/test/ELF/Inputs/relocation-copy-alias.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/relocation-copy-alias.s` is a ELF auxiliary input object source for weak, copy, relocation, reloc behavior on elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.data`; exported or referenced symbols include `a1`, `a2`, `b1`, `b2`, `b3`; notable directives/attributes include `.globl a1`, `.type a1, @object`, `.weak a2`, `.type a2, @object`, `.weak b1`, `.type b1, @object`, `.weak b2`, `.type b2, @object`, `.globl b3`, `.type b3, @object`; relocations named in the file include none visible in this file. The file has 25 source lines and exercises themes: weak, copy, relocation, reloc.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `a1`, `a2`, `b1`, `b2`, `b3` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
