# Research: sources/llvm-project/lld/test/ELF/lto/slp-vectorize-pm.ll

## Purpose
`slp-vectorize-pm.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `CHECK-O0-SLP`, `CHECK-O1-SLP`, `CHECK-O2-SLP`, `CHECK-O3-SLP`, `CHECK-O0-LPV`, `CHECK-O1-LPV`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test SLP and Loop Vectorization are enabled by default at O2 and O3..

## Important APIs and Data Structures
- Primary exercised mechanisms: `LTO plugin option compatibility`, `shared object output`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `opt`, `ld.lld`, `FileCheck`, `llvm-dis`.
- Notable symbols and labels: `foo`, `entry`, `for.body`, `for.end`.
- Important assembler/directive data: `.end, label %for.body, !llvm.loop !0`, `.end:`.
- FileCheck namespaces: `CHECK-O0-SLP`, `CHECK-O1-SLP`, `CHECK-O2-SLP`, `CHECK-O3-SLP`, `CHECK-O0-LPV`, `CHECK-O1-LPV`, `CHECK-O2-LPV`, `CHECK-O3-LPV`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt -module-summary %s -o %t.o`
- Command sample: `ld.lld --plugin-opt=debug-pass-manager --plugin-opt=O0 --plugin-opt=save-temps -shared -o %t1.o %t.o 2>&1 | FileCheck %s --check-prefix=CHECK-O0-SLP`
- Command sample: `llvm-dis %t.o.4.opt.bc -o - | FileCheck %s --check-prefix=CHECK-O0-LPV`
- Command sample: `ld.lld --plugin-opt=debug-pass-manager --plugin-opt=O1 --plugin-opt=save-temps -shared -o %t2.o %t.o 2>&1 | FileCheck %s --check-prefix=CHECK-O1-SLP`
- Command sample: `llvm-dis %t.o.4.opt.bc -o - | FileCheck %s --check-prefix=CHECK-O1-LPV`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `ld.lld`, `FileCheck`, `llvm-dis`.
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
- Expected output is verified by FileCheck prefixes: `CHECK-O0-SLP`, `CHECK-O1-SLP`, `CHECK-O2-SLP`, `CHECK-O3-SLP`, `CHECK-O0-LPV`, `CHECK-O1-LPV`, `CHECK-O2-LPV`, `CHECK-O3-LPV`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
