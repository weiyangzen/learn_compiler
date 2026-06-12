# Research: sources/llvm-project/lld/test/ELF/Inputs/ppc64-tls-ie-le.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/ppc64-tls-ie-le.s` is a ELF auxiliary input object source for tls, version behavior on ppc64, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.tdata,"awT",@progbits`; exported or referenced symbols include `c`, `s`, `i`, `l`; notable directives/attributes include `.type c,@object # @c`, `.globl c`, `.type s,@object # @s`, `.globl s`, `.type i,@object # @i`, `.globl i`, `.type l,@object # @l`, `.globl l`; relocations named in the file include none visible in this file. The file has 29 source lines and exercises themes: tls, version.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `c`, `s`, `i`, `l` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: ppc64, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
TLS model, section alignment, and relocation relaxation are architecture-sensitive.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `ppc64, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
