# Research: sources/llvm-project/lld/test/ELF/mips-got-weak.s

## Purpose
`mips-got-weak.s` is a lit regression test for weak/weak_odr symbol handling. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `NOSYM`, `SYM`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check R_MIPS_GOT16 relocation against weak symbols..

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `symbolic binding`, `MIPS relocations`, `MIPS GOT references`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Notable symbols and labels: `sym`, `foo`, `bar`, `func`.
- Important assembler/directive data: `.text`, `.data`, `.word 0`.
- FileCheck namespaces: `CHECK`, `NOSYM`, `SYM`.

## Control Flow
- The lit flow has 5 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %t.o`
- Command sample: `ld.lld %t.o -shared -o %t1.so`
- Command sample: `llvm-readelf -r --dyn-syms --dynamic-table -A %t1.so | FileCheck -check-prefixes=CHECK,NOSYM %s`
- Command sample: `ld.lld %t.o -shared -Bsymbolic -o %t2.so`
- Command sample: `llvm-readelf -r --dyn-syms --dynamic-table -A %t2.so | FileCheck -check-prefixes=CHECK,SYM %s`
- Covered link/output modes include: `shared link`, `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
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
- Build/test signal is successful execution of all 5 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `NOSYM`, `SYM`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
