# Research: sources/llvm-project/lld/test/ELF/Inputs/aarch64-btipac1.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/aarch64-btipac1.s` is a ELF auxiliary input object source for bti, pac behavior on aarch64, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".note.gnu.property", "a"`, `.text`; exported or referenced symbols include `func2`, `func3`; notable directives/attributes include `.globl func2`, `.type func2,@function`, `.globl func3`, `.type func3, @function`, `.note.gnu.property`, `.section ".note.gnu.property"`; relocations named in the file include none visible in this file. The file has 19 source lines and exercises themes: bti, pac.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `func2`, `func3` are consumed by parent tests. Instruction/control-transfer cues visible in the source include `func3`.

## Dependencies
target assumptions: aarch64, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `aarch64, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
