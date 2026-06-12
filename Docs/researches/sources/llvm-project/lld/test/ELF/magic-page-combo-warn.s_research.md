# Research: sources/llvm-project/lld/test/ELF/magic-page-combo-warn.s

## Purpose
`magic-page-combo-warn.s` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `WARN`, `OMAGIC`, `NMAGIC`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test that we warn when a page size is set and paging is disabled by -n or -N..

## Important APIs and Data Structures
- Primary exercised mechanisms: `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `_start`.
- Important assembler/directive data: `.section .ro,"a"`, `.section .rw,"aw"`, `.section .rx,"ax"`.
- FileCheck namespaces: `WARN`, `OMAGIC`, `NMAGIC`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`
- Command sample: `ld.lld -z max-page-size=0x10 -z common-page-size=0x10 -N %t -o %t2 2>&1 | FileCheck --check-prefix=WARN %s`
- Command sample: `llvm-readobj --program-headers %t2 | FileCheck --check-prefix=OMAGIC %s`
- Command sample: `ld.lld -z max-page-size=0x10 -z common-page-size=0x10 --omagic %t -o %t2 2>&1 | FileCheck --check-prefix=WARN %s`
- Command sample: `llvm-readobj --program-headers %t2 | FileCheck --check-prefix=OMAGIC %s`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 9 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `WARN`, `OMAGIC`, `NMAGIC`.
