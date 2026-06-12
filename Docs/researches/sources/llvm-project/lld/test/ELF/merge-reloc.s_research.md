# Research: sources/llvm-project/lld/test/ELF/merge-reloc.s

## Purpose
`merge-reloc.s` is a lit regression test for mergeable input sections and string/data coalescing. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `OBJDUMP`, `CHECK-PDE`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test that we keep a SHT_REL[A] section which relocates a SHF_MERGE section; in -r mode. The relocated SHF_MERGE section is handled as non-mergeable..

## Important APIs and Data Structures
- Primary exercised mechanisms: `mergeable sections`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`.
- Notable symbols and labels: `foo`.
- Important assembler/directive data: `.text PROGBITS 0000000000000000 000040 000000 00 AX 0 0 4`, `.rodata.1 PROGBITS 0000000000000000 000040 000004 04 AM 0 0 4`, `.rodata.2 PROGBITS 0000000000000000 000048 000008 08 AM 0 0 8`, `.rodata.cst8 PROGBITS 0000000000000000 000050 000010 08 AM 0 0 1`, `.rodata.cst8 RELA 0000000000000000 000068 000030 18 I 9 4 8`, `.rodata.1:`, `.rodata.2:`, `.rodata.cst8:`.
- FileCheck namespaces: `CHECK`, `OBJDUMP`, `CHECK-PDE`.

## Control Flow
- The lit flow has 6 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`
- Command sample: `ld.lld %t.o -r -o %t.ro`
- Command sample: `llvm-readelf -S %t.ro | FileCheck %s`
- Command sample: `llvm-objdump -s %t.ro | FileCheck %s --check-prefix=OBJDUMP`
- Command sample: `ld.lld %t.o -o %t`
- Additional commands cover alternate modes or negative cases; 1 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-pc-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`.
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
- Build/test signal is successful execution of all 6 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `OBJDUMP`, `CHECK-PDE`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
