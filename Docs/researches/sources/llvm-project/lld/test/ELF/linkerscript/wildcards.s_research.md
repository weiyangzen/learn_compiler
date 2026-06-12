# Research: sources/llvm-project/lld/test/ELF/linkerscript/wildcards.s

## Purpose
Verifies linker-script semantics in ld.lld for the script expression or wildcard behavior encoded by the test.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `x86_64-unknown-linux`.
- Section constructs include `.text : { *(.abc .abx) } }" > a.t`, `.text         00000008`, `.text : { *(.abc .ab?) } }" > b.t`, `.text : { *(.abc .ab*) } }" > c.t`, `.text         0000000c`, `.text : { *(.a*) } }" > d.t`, `.text         00000014`, `.text`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64-unknown-linux asm -o a.o; echo "SECTIONS { \`. The file contains 29 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.

## Integration points
- Integrates with ld.lld linker-script parsing and output-section assignment logic.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- Linker-script wildcard and assignment behavior is order-sensitive; broad wildcard changes can accidentally move orphan sections or alter symbol visibility.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 29 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
