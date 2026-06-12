# Research: sources/llvm-project/lld/test/ELF/lto/version-script2.ll

## Purpose
`version-script2.ll` is a lit regression test for version-script symbol binding. The observable contract is encoded with FileCheck prefixes such as `UNDEF`, `CHECK`, `RELOCATABLE`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: For non-relocatable output, test we parse symbol versions after LTO,; otherwise we may get a symbol named "foo@@VER1", but not "foo" with the; version VER1..

## Important APIs and Data Structures
- Primary exercised mechanisms: `version-script export control`, `shared object output`, `LLVM IR module syntax`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `split-file`, `llvm-as`, `llvm-mc`, `ld.lld`, `not`, `FileCheck`, `llvm-readelf`.
- Notable symbols and labels: `bar`, `bar@@@VER1`.
- FileCheck namespaces: `UNDEF`, `CHECK`, `RELOCATABLE`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `split-file %s %t`
- Command sample: `llvm-as %t/ir -o %t.o`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %t/asm -o %tbar.o`
- Command sample: `ld.lld %tbar.o -shared --soname=tbar --version-script %t/ver -o %tbar.so`
- Command sample: `not ld.lld %t.o -o /dev/null -shared --version-script %t/ver 2>&1 | FileCheck %s --check-prefix=UNDEF`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`, `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `split-file`, `llvm-as`, `llvm-mc`, `ld.lld`, `not`, `FileCheck`, `llvm-readelf`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- Within LLD this maps to the ELF LTO pipeline, including symbol resolution before optimization, internalization/export policy, backend code generation, and optional ThinLTO index handling.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.
- LTO tests are sensitive to optimization pipeline changes, pass-manager defaults, summary metadata semantics, and save-temps filename conventions.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 9 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `UNDEF`, `CHECK`, `RELOCATABLE`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
