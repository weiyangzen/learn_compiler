# Research: sources/llvm-project/lld/test/ELF/linkerscript/wildcards2.s

## Purpose
Verifies linker-script semantics in ld.lld for the script expression or wildcard behavior encoded by the test.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/features: `x86_64-unknown-linux`.
- Section constructs include `.text : { *(.abc) } }" > %t.script`, `.text         00000004`, `.text`, `.section .abc,"ax",@progbits`, `.section aabc,"ax",@progbits`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t; echo "SECTIONS { \; .text : { *(.abc) } }" > %t.script`. The file contains 6 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration points
- Integrates with ld.lld linker-script parsing and output-section assignment logic.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- Linker-script wildcard and assignment behavior is order-sensitive; broad wildcard changes can accidentally move orphan sections or alter symbol visibility.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 6 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
