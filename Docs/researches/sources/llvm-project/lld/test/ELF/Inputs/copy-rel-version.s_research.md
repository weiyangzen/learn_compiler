# Research: sources/llvm-project/lld/test/ELF/Inputs/copy-rel-version.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/copy-rel-version.s` is a ELF auxiliary input object source for copy, version, symver behavior on elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.data`; exported or referenced symbols include `foo_v1`, `foo_v2`, `foo`; notable directives/attributes include `.global foo_v1`, `.symver foo_v1, foo@v1, remove`, `.type foo_v1, @object`, `.global foo_v2`, `.symver foo_v2, foo@v2, remove`, `.type foo_v2, @object`, `.global foo`, `.symver foo, foo@@@v3`, `.type foo, @object`; relocations named in the file include none visible in this file. The file has 22 source lines and exercises themes: copy, version, symver.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `foo_v1`, `foo_v2`, `foo` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
