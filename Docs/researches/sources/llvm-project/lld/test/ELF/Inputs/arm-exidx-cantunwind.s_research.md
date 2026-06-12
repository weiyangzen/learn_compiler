# Research: sources/llvm-project/lld/test/ELF/Inputs/arm-exidx-cantunwind.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/arm-exidx-cantunwind.s` is a ELF auxiliary input object source for exidx behavior on arm, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. Functions that will generate a .ARM.exidx section with SHF_LINK_ORDER dependency on the progbits section containing the .cantunwind directive

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.func1, "ax",%progbits`, `.func2, "ax", %progbits`, `.func3, "ax",%progbits`, `.text, "ax",%progbits`; exported or referenced symbols include `func1`, `func2`, `func3`, `func4`, `func5`; notable directives/attributes include `.globl func1`, `.globl func2`, `.globl func3`, `.globl func4`, `.globl func5`; relocations named in the file include none visible in this file. The file has 40 source lines and exercises themes: exidx.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `func1`, `func2`, `func3`, `func4`, `func5` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: arm, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `arm, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
