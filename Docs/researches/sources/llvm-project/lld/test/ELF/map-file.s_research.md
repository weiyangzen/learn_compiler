# Research: sources/llvm-project/lld/test/ELF/map-file.s

## Purpose
`map-file.s` is a lit regression test for ELF map file generation. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `CHECK2`, `FAIL`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: A relocation error does not suppress the output..

## Important APIs and Data Structures
- Primary exercised mechanisms: `map printing`, `map file output`, `shared object output`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `echo`, `ld.lld`, `rm`, `llvm-ar`, `FileCheck`, `not`.
- Notable symbols and labels: `_start`, `_Z1fi`, `bar`, `local`, `common`, `4`, `16`, `abs`.
- Important assembler/directive data: `.reloc ., R_X86_64_RELATIVE, 0' | llvm-mc -filetype=obj -triple=x86_64 - -o %t7.o`, `.cfi_startproc`, `.cfi_endproc`, `.quad sharedFoo`, `.quad sharedBar`, `.byte 0xe8`, `.long sharedFunc1 - .`, `.long sharedFunc2 - .`.
- FileCheck namespaces: `CHECK`, `CHECK2`, `FAIL`.

## Control Flow
- The lit flow has 18 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t1.o`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/map-file2.s -o %t2.o`
- Command sample: `echo '.global bah; bah:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t3.o`
- Command sample: `echo '.global baz; baz: ret' | llvm-mc -filetype=obj -triple=x86_64 - -o %t4.o`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/map-file5.s -o %t5.o`
- Additional commands cover alternate modes or negative cases; 13 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `map output`, `map file`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`.
- External test inputs referenced by this file: `Inputs/map-file2.s`, `Inputs/map-file5.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `echo`, `ld.lld`, `rm`, `llvm-ar`, `FileCheck`, `not`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For map output, the test checks how output sections, input sections, symbols, synthetic sections, and archive/DSO members are surfaced in linker maps.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 18 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `CHECK2`, `FAIL`.
