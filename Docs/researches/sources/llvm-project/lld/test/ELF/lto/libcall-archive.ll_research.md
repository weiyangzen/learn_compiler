# Research: sources/llvm-project/lld/test/ELF/lto/libcall-archive.ll

## Purpose
`libcall-archive.ll` is a lit regression test for compiler-emitted libcalls and archive extraction. The observable contract is encoded with FileCheck prefixes such as `CHECK-WHY`, `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `llvm-as`, `llvm-mc`, `llvm-ar`, `ld.lld`, `FileCheck`, `llvm-nm`.
- Notable symbols and labels: `_start`, `entry`, `llvm.memcpy.p0.p0.i64`.
- FileCheck namespaces: `CHECK-WHY`, `CHECK`.

## Control Flow
- The lit flow has 10 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -f %t.a`
- Command sample: `llvm-as -o %t.o %s`
- Command sample: `llvm-as -o %t2.o %S/Inputs/libcall-archive.ll`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux -o %t3.o %S/Inputs/libcall-archive.s`
- Command sample: `llvm-ar rcs %t.a %t2.o %t3.o`
- Additional commands cover alternate modes or negative cases; 5 command(s) are part of the same source-local test flow.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux`, `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/libcall-archive.ll`, `Inputs/libcall-archive.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `llvm-as`, `llvm-mc`, `llvm-ar`, `ld.lld`, `FileCheck`, `llvm-nm`.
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
- Build/test signal is successful execution of all 10 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK-WHY`, `CHECK`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
