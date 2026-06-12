# Research: sources/llvm-project/lld/test/ELF/merge-piece-oob.s

## Purpose
`merge-piece-oob.s` is a lit regression test for mergeable input sections and string/data coalescing. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `GC`, `RELOC`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test out-of-bounds section symbol offsets in SHF_MERGE sections.; Non-section symbols and offset <= section_size are accepted, matching GNU ld.; OOB section-symbol offsets diagnose (or warn)..

## Important APIs and Data Structures
- Primary exercised mechanisms: `section garbage collection`, `shared object output`, `mergeable sections`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `not`, `ld.lld`, `FileCheck`, `llvm-readelf`.
- Notable symbols and labels: `_start`, `a0`, `fixed_end`, `str_end`.
- Important assembler/directive data: `.rodata.str1.1 is "abc\0" (4 bytes). offset<=size is accepted.`, `.rodata.str1.1): offset 0x5 is outside the section`, `.data.retain references .foo-2 as well.`, `.data is discarded but .data.retain (SHF_GNU_RETAIN) is kept.`, `.data`, `.quad .foo + 8`, `.quad .rodata.str1.1 + 4`, `.quad str_end`.
- FileCheck namespaces: `CHECK`, `GC`, `RELOC`.

## Control Flow
- The lit flow has 7 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64`
- Command sample: `llvm-mc %s -o %t.err.o -filetype=obj -triple=x86_64 --defsym=ERR=1`
- Command sample: `not ld.lld --threads=1 %t.err.o -o /dev/null -shared 2>&1 | FileCheck %s -DPREFIX=error --implicit-check-not=error:`
- Command sample: `ld.lld --threads=1 %t.err.o -o /dev/null -shared --noinhibit-exec 2>&1 | FileCheck %s -DPREFIX=warning --implicit-check-not=warning:`
- Command sample: `not ld.lld %t.err.o -o /dev/null --gc-sections 2>&1 | FileCheck %s --check-prefix=GC`
- Additional commands cover alternate modes or negative cases; 2 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`, `section GC`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `not`, `ld.lld`, `FileCheck`, `llvm-readelf`.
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
- Build/test signal is successful execution of all 7 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `GC`, `RELOC`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
