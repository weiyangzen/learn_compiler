# Research: sources/llvm-project/lld/test/ELF/Inputs/arm-attributes1.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/arm-attributes1.s` is a ELF auxiliary input object source for got behavior on arm, thumb, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. Input that generates an object with a populated SHT_ARM_ATTRIBUTES section

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `func`; notable directives/attributes include `.globl func`, `.type func,%function`, `.eabi_attribute 67, "2.09" @ Tag_conformance`, `.eabi_attribute 6, 10 @ Tag_CPU_arch`, `.eabi_attribute 7, 65 @ Tag_CPU_arch_profile`, `.eabi_attribute 8, 1 @ Tag_ARM_ISA_use`, `.eabi_attribute 9, 2 @ Tag_THUMB_ISA_use`, `.eabi_attribute 15, 1 @ Tag_ABI_PCS_RW_data`, `.eabi_attribute 16, 1 @ Tag_ABI_PCS_RO_data`, `.eabi_attribute 17, 2 @ Tag_ABI_PCS_GOT_use`; relocations named in the file include none visible in this file. The file has 29 source lines and exercises themes: got.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `func` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: arm, thumb, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `arm, thumb, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
