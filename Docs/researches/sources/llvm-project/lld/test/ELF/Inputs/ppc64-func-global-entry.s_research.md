# Research: sources/llvm-project/lld/test/ELF/Inputs/ppc64-func-global-entry.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/ppc64-func-global-entry.s` is a ELF auxiliary input object source for version behavior on ppc64, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. %bb.0: # %entry

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.toc,"aw",@progbits`, `.data`; exported or referenced symbols include `foo_external_diff`, `glob2`; notable directives/attributes include `.globl foo_external_diff # -- Begin function foo_external_diff`, `.type foo_external_diff,@function`, `.type glob2,@object # @glob2`, `.globl glob2`; relocations named in the file include none visible in this file. The file has 35 source lines and exercises themes: version.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `foo_external_diff`, `glob2` are consumed by parent tests. Instruction/control-transfer cues visible in the source include `3`.

## Dependencies
target assumptions: ppc64, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `ppc64, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
