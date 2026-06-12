# Research: sources/llvm-project/lld/test/ELF/Inputs/mips-dynamic.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/mips-dynamic.s` is a ELF auxiliary input object source for mips dynamic behavior on mips, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.data`; exported or referenced symbols include `_foo`, `foo0`, `foo1`, `data0`, `data1`; notable directives/attributes include `.globl _foo`, `.globl foo0`, `.type foo0, @function`, `.globl foo1`, `.type foo1, @function`, `.globl data0`, `.type data0, @object`, `.globl data1`, `.type data1, @object`; relocations named in the file include none visible in this file. The file has 28 source lines and exercises themes: minimal object/linker fixture behavior.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `_foo`, `foo0`, `foo1`, `data0`, `data1` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: mips, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `mips, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
