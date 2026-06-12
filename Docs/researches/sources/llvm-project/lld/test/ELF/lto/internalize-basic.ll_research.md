# Research: sources/llvm-project/lld/test/ELF/lto/internalize-basic.ll

## Purpose
`internalize-basic.ll` is a lit regression test for LTO symbol internalization. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `SYMTAB`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that _start is not internalized.; Check that the foo and bar functions are correctly internalized.; Check foo and bar are not emitted to the .symtab.

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `dso_local inference`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `ld.lld`, `llvm-dis`, `FileCheck`, `llvm-readelf`.
- Notable symbols and labels: `_start`, `bar`, `foo`.
- FileCheck namespaces: `CHECK`, `SYMTAB`.

## Control Flow
- The lit flow has 4 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t.o`
- Command sample: `ld.lld %t.o -o %t2 -save-temps`
- Command sample: `llvm-dis < %t2.0.2.internalize.bc | FileCheck %s`
- Command sample: `llvm-readelf --syms %t2 | FileCheck --check-prefix=SYMTAB %s`
- Covered link/output modes include: `save-temps`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `ld.lld`, `llvm-dis`, `FileCheck`, `llvm-readelf`.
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
- Build/test signal is successful execution of all 4 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `SYMTAB`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
