# Research: sources/llvm-project/lld/test/ELF/map-file-copy.s

## Purpose
`map-file-copy.s` is a lit regression test for ELF map file generation. The observable contract is encoded with FileCheck prefixes such as `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Both TUs reference func/copy which need a canonical PLT entry/copy relocation.; Test we print func/copy just once.; Ideally this is displayed as copy@v2..

## Important APIs and Data Structures
- Primary exercised mechanisms: `version-script export control`, `map file output`, `shared object output`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `_start`, `func`, `func@@@v1`, `func@v1`, `remove`, `@function`, `copy`, `@object`.
- Important assembler/directive data: `.bss.rel.ro`, `.bss.rel.ro)`, `.section .rodata,"a"`, `.byte 1`, `.size copy, 1`.
- FileCheck namespaces: `CHECK`.

## Control Flow
- The lit flow has 7 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `split-file %s %t`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %t/1.s -o %t/1.o`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %t/2.s -o %t/2.o`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %t/3.s -o %t/3.o`
- Command sample: `ld.lld -shared -soname=3 --version-script=%t/3.ver %t/3.o -o %t/3.so`
- Additional commands cover alternate modes or negative cases; 2 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `map file`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`.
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
- Build/test signal is successful execution of all 7 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`.
