# Research: sources/llvm-project/lld/test/ELF/lto/devirt_vcall_vis_export_dynamic.ll

## Purpose
`devirt_vcall_vis_export_dynamic.ll` is a lit regression test for whole-program devirtualization and vtable/type metadata. The observable contract is encoded with FileCheck prefixes such as `REMARK`, `REMARK-AONLY`, `CHECK-IR`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test that dynamically exported symbols prevent devirtualization.; First check that we get devirtualization without any export dynamic options.; Index based WPD.

## Important APIs and Data Structures
- Primary exercised mechanisms: `whole-program visibility`, `dynamic symbol export`, `dynamic-list export control`, `save-temps pipeline artifacts`, `shared object output`, `type test intrinsic`, `assume intrinsic`, `type metadata`, `vcall visibility metadata`, `llvm.used retention`.
- Test tools/APIs: `opt`, `ld.lld`, `FileCheck`, `llvm-dis`, `echo`, `llvm-mc`, `not`.
- Notable symbols and labels: `_ZTV1B`, `_ZTV1C`, `_ZTV1D`, `llvm.used`, `_start`, `entry`, `llvm.type.test`, `llvm.assume`, `_ZN1B1fEi`, `_ZN1A1nEi`, `_ZN1C1fEi`, `_ZN1D1mEi`.
- FileCheck namespaces: `REMARK`, `REMARK-AONLY`, `CHECK-IR`.

## Control Flow
- The lit flow has 41 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt --thinlto-bc -o %t2.o %s`
- Command sample: `ld.lld %t2.o -o %t3 -save-temps --lto-whole-program-visibility -mllvm -pass-remarks=. 2>&1 | FileCheck %s --check-prefix=REMARK`
- Command sample: `llvm-dis %t2.o.4.opt.bc -o - | FileCheck %s --check-prefix=CHECK-IR`
- Command sample: `ld.lld %t2.o -o %t3 -save-temps --lto-whole-program-visibility -mllvm -pass-remarks=. --export-dynamic 2>&1 | FileCheck %s --check-prefix=REMARK`
- Command sample: `opt --thinlto-bc --thinlto-split-lto-unit -o %t.o %s`
- Additional commands cover alternate modes or negative cases; 36 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `save-temps`, `ThinLTO option`, `export dynamic`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`, `x86_64-grtev4-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `ld.lld`, `FileCheck`, `llvm-dis`, `echo`, `llvm-mc`, `not`.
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
- Build/test signal is successful execution of all 41 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `REMARK`, `REMARK-AONLY`, `CHECK-IR`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
