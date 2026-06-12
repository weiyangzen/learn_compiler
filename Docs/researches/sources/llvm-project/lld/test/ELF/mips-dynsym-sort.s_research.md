# Research: sources/llvm-project/lld/test/ELF/mips-dynsym-sort.s

## Purpose
`mips-dynsym-sort.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check the order of dynamic symbols for the MIPS target.; Since all these symbols have global binding,; the Symbols section contains them in the original order..

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `MIPS GOT references`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `v1`, `v2`, `v3`, `__start`.
- Important assembler/directive data: `.data`, `.text`.
- FileCheck namespaces: `CHECK`.

## Control Flow
- The lit flow has 6 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %t-be.o`
- Command sample: `ld.lld -shared %t-be.o -o %t-be.so`
- Command sample: `llvm-readobj --symbols --dyn-syms %t-be.so | FileCheck %s`
- Command sample: `llvm-mc -filetype=obj -triple=mipsel-unknown-linux %s -o %t-el.o`
- Command sample: `ld.lld -shared %t-el.o -o %t-el.so`
- Additional commands cover alternate modes or negative cases; 1 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`, `mipsel-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For MIPS coverage, integration points include architecture-specific relocation classification, GOT layout, ABI flags, dynamic table tags, and readelf decoding.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: mips`.
- Build/test signal is successful execution of all 6 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`.
