# Research: sources/llvm-project/lld/test/ELF/mips-align-err.s

## Purpose
`mips-align-err.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `MIPS relocations`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `mkdir`, `llvm-mc`, `not`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `__start`.
- Important assembler/directive data: `.text+0x1): unsupported jump/branch instruction between ISA modes referenced by R_MIPS_PC16 relocation`, `.text+0x1): improper alignment for relocation R_MIPS_PC16: 0xB is not aligned to 4 bytes`.
- FileCheck namespaces: `CHECK`.

## Control Flow
- The lit flow has 4 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && mkdir %t && cd %t`
- Command sample: `llvm-mc -filetype=obj -triple=mips -mcpu=mips32r6 %s -o a.o`
- Command sample: `llvm-mc -filetype=obj -triple=mips -mcpu=mips32r6 %S/Inputs/mips-align-err.s -o b.o`
- Command sample: `not ld.lld a.o b.o 2>&1 | FileCheck %s --implicit-check-not=error:`

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips`.
- External test inputs referenced by this file: `Inputs/mips-align-err.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `mkdir`, `llvm-mc`, `not`, `ld.lld`, `FileCheck`.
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
- Build/test signal is successful execution of all 4 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`.
