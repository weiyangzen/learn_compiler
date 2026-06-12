# Research: sources/llvm-project/lld/test/ELF/mips-32.s

## Purpose
`mips-32.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `SYM`, `BE`, `EL`, `REL`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check R_MIPS_32 relocation calculation.; ^-- v2+4 ^-- v1.

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `MIPS relocations`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `echo`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readelf`.
- Notable symbols and labels: `v2`, `v1`.
- Important assembler/directive data: `.data ALIGN(0x1000) : { *(.data) } \`, `.data`, `.word v2+4 # R_MIPS_32 target v2 addend 4`, `.word v1 # R_MIPS_32 target v1 addend 0`, `.data 00000000 v1`, `.data:`.
- FileCheck namespaces: `SYM`, `BE`, `EL`, `REL`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `echo "SECTIONS { . = 0x10000; .data ALIGN(0x1000) : { *(.data) } }" > %t.script`
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %t-be.o`
- Command sample: `ld.lld -shared %t-be.o -script %t.script -o %t-be.so`
- Command sample: `llvm-objdump -t -s %t-be.so | FileCheck --check-prefixes=SYM,BE %s`
- Command sample: `llvm-readelf -r -s --dynamic-table -A %t-be.so | FileCheck -check-prefix=REL %s`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`, `mipsel-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `echo`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readelf`.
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
- Build/test signal is successful execution of all 9 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `SYM`, `BE`, `EL`, `REL`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
