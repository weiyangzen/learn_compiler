# Research: sources/llvm-project/lld/test/ELF/mips-elf-flags-err.s

## Purpose
`mips-elf-flags-err.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `R1R2`, `R3R32`, `R6OCTEON`, `OCTEON`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check MIPS ELF ISA flag calculation if input files have different ISAs.; Check that lld does not allow to link incompatible ISAs.; Check that lld take in account EF_MIPS_MACH_XXX ISA flags.

## Important APIs and Data Structures
- Primary exercised mechanisms: `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Notable symbols and labels: `__start`.
- Important assembler/directive data: `.option pic0`, `.text`.
- FileCheck namespaces: `R1R2`, `R3R32`, `R6OCTEON`, `OCTEON`.

## Control Flow
- The lit flow has 14 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux -mcpu=mips32 %S/Inputs/mips-dynamic.s -o %t1.o`
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux -mcpu=mips32r2 %s -o %t2.o`
- Command sample: `ld.lld %t1.o %t2.o -o %t.exe`
- Command sample: `llvm-readobj -h %t.exe | FileCheck -check-prefix=R1R2 %s`
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux -mcpu=mips3 %S/Inputs/mips-dynamic.s -o %t1.o`
- Additional commands cover alternate modes or negative cases; 9 command(s) are part of the same source-local test flow.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`, `mips64-unknown-linux`.
- External test inputs referenced by this file: `Inputs/mips-dynamic.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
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
- Build/test signal is successful execution of all 14 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `R1R2`, `R3R32`, `R6OCTEON`, `OCTEON`.
