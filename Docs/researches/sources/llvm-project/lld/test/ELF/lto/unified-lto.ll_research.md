# Research: sources/llvm-project/lld/test/ELF/lto/unified-lto.ll

## Purpose
`unified-lto.ll` is a lit regression test for ELF LTO linking behavior. The observable contract is encoded with FileCheck prefixes such as `ERR`, `FULL`, `THIN`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `opt`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- Notable symbols and labels: `_start`.
- FileCheck namespaces: `ERR`, `FULL`, `THIN`.

## Control Flow
- The lit flow has 13 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt -thinlto-bc -thinlto-split-lto-unit -unified-lto %s -o %t0.o`
- Command sample: `opt -thinlto-bc -thinlto-split-lto-unit %s -o %t1.o`
- Command sample: `ld.lld --lto=full %t0.o -o %t0`
- Command sample: `llvm-readelf -s %t0 | FileCheck %s --check-prefix=FULL`
- Command sample: `ld.lld --lto=thin %t0.o -o %t0`
- Additional commands cover alternate modes or negative cases; 8 command(s) are part of the same source-local test flow.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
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
- Build/test signal is successful execution of all 13 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `ERR`, `FULL`, `THIN`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
