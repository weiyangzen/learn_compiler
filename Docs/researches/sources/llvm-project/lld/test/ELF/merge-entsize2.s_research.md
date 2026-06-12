# Research: sources/llvm-project/lld/test/ELF/merge-entsize2.s

## Purpose
`merge-entsize2.s` is a lit regression test for mergeable input sections and string/data coalescing. The observable contract is encoded with FileCheck prefixes such as `SEC`, `HEX`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that SHF_MERGE sections with the same name, sh_flags and sh_entsize; are grouped together and can be merged within the group.; .cst 0 and .cst 1 are merged (sh_entsize=4). The result and .cst 2 and.

## Important APIs and Data Structures
- Primary exercised mechanisms: `mergeable sections`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Important assembler/directive data: `.section .cst,"aM",@progbits,4,unique,0`, `.align 2`, `.long 1`, `.long 0`, `.long 2`, `.section .cst,"aM",@progbits,4,unique,1`, `.align 4`, `.section .cst,"aM",@progbits,8,unique,2`.
- FileCheck namespaces: `SEC`, `HEX`.

## Control Flow
- The lit flow has 7 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`
- Command sample: `ld.lld %t.o -o %t`
- Command sample: `llvm-readelf -S %t | FileCheck --check-prefix=SEC %s`
- Command sample: `llvm-readelf -x .cst %t | FileCheck --check-prefix=HEX %s`
- Command sample: `ld.lld -O0 -r %t.o -o %t1.o`
- Additional commands cover alternate modes or negative cases; 2 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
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
- Expected output is verified by FileCheck prefixes: `SEC`, `HEX`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
