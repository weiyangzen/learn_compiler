# Research: sources/llvm-project/lld/test/ELF/Inputs/x86-64-split-stack-main.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/x86-64-split-stack-main.s` is a ELF auxiliary input object source for x86 64 split stack main behavior on elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.note.GNU-stack,"",@progbits`; exported or referenced symbols include `non_split`, `non_split_hidden`, `non_function_text_symbol`; notable directives/attributes include `.global non_split`, `.type non_split,@function`, `.global non_split_hidden`, `.hidden non_split_hidden`, `.type non_split_hidden,@function`, `.global non_function_text_symbol`, `.type non_function_text_symbol,@STT_OBJECT`; relocations named in the file include none visible in this file. The file has 23 source lines and exercises themes: minimal object/linker fixture behavior.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `non_split`, `non_split_hidden`, `non_function_text_symbol` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
