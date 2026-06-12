# Research: sources/llvm-project/lld/test/ELF/Inputs/i386-static-tls-model2.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/i386-static-tls-model2.s` is a ELF auxiliary input object source for tls, got, R_386_TLS_GOTIE behavior on i386, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".tdata", "awT", @progbits`, `.foo, "aw"`; exported or referenced symbols include `var`, `_start`; notable directives/attributes include `.globl var`, `.global _start`; relocations named in the file include `R_386_TLS_GOTIE`. The file has 9 source lines and exercises themes: tls, got, R_386_TLS_GOTIE.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `var`, `_start` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: i386, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
TLS model, section alignment, and relocation relaxation are architecture-sensitive; relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `i386, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
