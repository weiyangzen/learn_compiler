# Research: sources/llvm-project/lld/test/ELF/map-file-64bit.s

## Purpose
`map-file-64bit.s` is a lit regression test for ELF map file generation. The observable contract is encoded with FileCheck prefixes such as `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test how we display the upper half of the address space, which is commonly; used by operating system kernels.; . = 0xffffffff80000000; has a misaligned Size column..

## Important APIs and Data Structures
- Primary exercised mechanisms: `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`.
- Important assembler/directive data: `.text`.
- FileCheck namespaces: `CHECK`.

## Control Flow
- The lit flow has 2 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 /dev/null -o %t.o`
- Command sample: `ld.lld -M -T %s %t.o -o /dev/null | FileCheck %s --match-full-lines --strict-whitespace`

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For map output, the test checks how output sections, input sections, symbols, synthetic sections, and archive/DSO members are surfaced in linker maps.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 2 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`.
