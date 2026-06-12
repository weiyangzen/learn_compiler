# Research: sources/llvm-project/lld/test/ELF/mips-elf-abi.s

## Purpose
`mips-elf-abi.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `DSO`, `EXE`, `PIE`, `REL`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check EI_ABIVERSION flags.

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `PIE output`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `__start`.
- Important assembler/directive data: `.text`.
- FileCheck namespaces: `DSO`, `EXE`, `PIE`, `REL`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %t.o`
- Command sample: `ld.lld -shared -o %t.so %t.o`
- Command sample: `llvm-readobj -h %t.so | FileCheck -check-prefix=DSO %s`
- Command sample: `ld.lld -o %t.exe %t.o`
- Command sample: `llvm-readobj -h %t.exe | FileCheck -check-prefix=EXE %s`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`, `PIE link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`.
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
- Expected output is verified by FileCheck prefixes: `DSO`, `EXE`, `PIE`, `REL`.
