# Research: sources/llvm-project/lld/test/ELF/mips-got-relocs.s

## Purpose
`mips-got-relocs.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `ELF`, `DIS`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check R_MIPS_GOT16 relocation calculation.; "v1 GOT entry address" - _gp; 0x30008 - 0x37FF0 = -0x7fe8 == 0x8018 == 32792.

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `MIPS relocations`, `MIPS GOT references`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `echo`, `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`.
- Notable symbols and labels: `__start`, `v1`.
- Important assembler/directive data: `.text : { *(.text) } \`, `.text`, `.data`, `.word 0`.
- FileCheck namespaces: `ELF`, `DIS`.

## Control Flow
- The lit flow has 15 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `echo "SECTIONS { . = 0x20000; .text : { *(.text) } . = 0x30000; .got : { *(.got) } }" > %t.script`
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %t-be.o`
- Command sample: `ld.lld %t-be.o --script %t.script -o %t-be.exe`
- Command sample: `llvm-readobj --sections -r --symbols -A %t-be.exe | FileCheck -check-prefix=ELF %s`
- Command sample: `llvm-objdump --no-print-imm-hex -d %t-be.exe | FileCheck --check-prefix=DIS %s`
- Additional commands cover alternate modes or negative cases; 10 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`, `mipsel-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `echo`, `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`.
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
- Build/test signal is successful execution of all 15 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `ELF`, `DIS`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
