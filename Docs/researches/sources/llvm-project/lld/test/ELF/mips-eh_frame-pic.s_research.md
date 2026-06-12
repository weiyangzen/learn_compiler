# Research: sources/llvm-project/lld/test/ELF/mips-eh_frame-pic.s

## Purpose
`mips-eh_frame-pic.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `NOPIC-ERR`, `NOPIC32-ERR`, `RELOCS`, `ABS32-RELOCS`, `ABS64-RELOCS`, `PIC64-RELOCS`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that we can link a shared library containing an eh_frame section without; -z notext. This was not possible LLVM started emitting values using the; DW_EH_PE_pcrel | DW_EH_PE_sdata4 encoding..

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `MIPS relocations`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `FileCheck`, `not`, `ld.lld`, `llvm-readelf`.
- Notable symbols and labels: `func`.
- Important assembler/directive data: `.text`, `.ent func`, `.cfi_startproc`, `.cfi_endproc`, `.end func`.
- FileCheck namespaces: `NOPIC-ERR`, `NOPIC32-ERR`, `RELOCS`, `ABS32-RELOCS`, `ABS64-RELOCS`, `PIC64-RELOCS`, `PIC32-RELOCS`, `ABS64-EH-FRAME`, `ABS32-EH-FRAME`, `PIC32-EH-FRAME`, `PIC64-EH-FRAME`, `NOPIC32-HDR`.

## Control Flow
- The lit flow has 18 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=mips64-unknown-linux %s -o %t-nopic.o`
- Command sample: `llvm-dwarfdump --eh-frame %t-nopic.o | FileCheck %s --check-prefix=ABS64-EH-FRAME`
- Command sample: `llvm-readobj -r %t-nopic.o | FileCheck %s --check-prefixes=RELOCS,ABS64-RELOCS`
- Command sample: `not ld.lld -shared %t-nopic.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=NOPIC-ERR`
- Command sample: `llvm-mc -filetype=obj -triple=mips64-unknown-linux --position-independent %s -o %t-pic.o`
- Additional commands cover alternate modes or negative cases; 13 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips64-unknown-linux`, `mips-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `FileCheck`, `not`, `ld.lld`, `llvm-readelf`.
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
- Build/test signal is successful execution of all 18 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `NOPIC-ERR`, `NOPIC32-ERR`, `RELOCS`, `ABS32-RELOCS`, `ABS64-RELOCS`, `PIC64-RELOCS`, `PIC32-RELOCS`, `ABS64-EH-FRAME`, `ABS32-EH-FRAME`, `PIC32-EH-FRAME`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
