# Research: sources/llvm-project/lld/test/ELF/lto/opt-remarks.ll

## Purpose
`opt-remarks.ll` is a lit regression test for optimization remarks emission. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `YAML`, `YAML-HOT`, `YAML-PASSES`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that @tinkywinky is inlined after optimizations..

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `shared object output`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `rm`, `ld.lld`, `opt`, `llvm-dis`, `FileCheck`, `cat`.
- Notable symbols and labels: `patatino`, `tinkywinky`, `main`.
- FileCheck namespaces: `CHECK`, `YAML`, `YAML-HOT`, `YAML-PASSES`.

## Control Flow
- The lit flow has 15 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t.o`
- Command sample: `rm -f %t.yaml %t1.yaml %t.hot.yaml %t.t300.yaml %t.t301.yaml`
- Command sample: `ld.lld --opt-remarks-filename %t.yaml %t.o -o %t -shared -save-temps`
- Command sample: `llvm-dis %t.0.4.opt.bc -o - | FileCheck %s`
- Command sample: `ld.lld --opt-remarks-with-hotness --opt-remarks-filename %t.hot.yaml %t.o -o %t -shared`
- Additional commands cover alternate modes or negative cases; 10 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `save-temps`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-scei-ps4`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `rm`, `ld.lld`, `opt`, `llvm-dis`, `FileCheck`, `cat`.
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
- Build/test signal is successful execution of all 15 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `YAML`, `YAML-HOT`, `YAML-PASSES`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
