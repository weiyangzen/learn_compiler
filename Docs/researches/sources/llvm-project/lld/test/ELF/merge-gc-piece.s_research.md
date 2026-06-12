# Research: sources/llvm-project/lld/test/ELF/merge-gc-piece.s

## Purpose
`merge-gc-piece.s` is a lit regression test for mergeable input sections and string/data coalescing. The observable contract is encoded with FileCheck prefixes such as `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `section garbage collection`, `shared object output`, `mergeable sections`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `sym`.
- Important assembler/directive data: `.section .foo,"aM",@progbits,8`, `.quad 42`, `.quad 43`, `.section .bar`, `.quad .foo + 1`, `.quad .foo + 2`.
- FileCheck namespaces: `CHECK`.

## Control Flow
- The lit flow has 3 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`
- Command sample: `ld.lld %t.o -o %t.so -shared --gc-sections`
- Command sample: `llvm-readobj -S --section-data %t.so | FileCheck %s`
- Covered link/output modes include: `shared link`, `section GC`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-pc-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For mergeable-section coverage, integration points include input-section piece splitting, string/data deduplication, relocation-to-piece accounting, and garbage collection.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 3 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`.
