# Research: sources/llvm-project/lld/test/ELF/Inputs/ppc64-callee-global-hidden.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/ppc64-callee-global-hidden.s` is a ELF auxiliary input object source for R_PPC64_REL24_NOTOC behavior on ppc64, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `func_extern`, `callee3_stother0_hidden`, `callee4_stother1_hidden`; notable directives/attributes include `.hidden callee3_stother0_hidden`, `.globl callee3_stother0_hidden`, `.hidden callee4_stother1_hidden`, `.globl callee4_stother1_hidden`; relocations named in the file include `R_PPC64_REL24_NOTOC`. The file has 15 source lines and exercises themes: R_PPC64_REL24_NOTOC.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `func_extern`, `callee3_stother0_hidden`, `callee4_stother1_hidden` are consumed by parent tests. Instruction/control-transfer cues visible in the source include `for`, `func_extern@notoc`.

## Dependencies
target assumptions: ppc64, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `ppc64, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
