# Research: sources/llvm-project/lld/test/ELF/lto/devirt_validate_vtable_typeinfos_no_rtti.ll

## Purpose
`devirt_validate_vtable_typeinfos_no_rtti.ll` is a lit regression test for whole-program devirtualization and vtable/type metadata. The observable contract is encoded with FileCheck prefixes such as `REMARK`, `VALIDATE`, `CHECK-COMMON-IR`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Common artifacts; With --lto-whole-program-visibility, we assume no native types can interfere; and thus proceed with devirtualization even in the presence of native types.

## Important APIs and Data Structures
- Primary exercised mechanisms: `whole-program visibility`, `save-temps pipeline artifacts`, `type test intrinsic`, `assume intrinsic`, `type metadata`, `vcall visibility metadata`, `llvm.used retention`, `dso_local inference`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `opt`, `cat`, `echo`, `ld.lld`, `FileCheck`, `llvm-dis`.
- Notable symbols and labels: `_ZTV1B`, `_ZTV1C`, `_ZTV1D`, `llvm.used`, `_start`, `entry`, `llvm.type.test`, `llvm.assume`, `_ZN1B1fEi`, `_ZN1A1nEi`, `_ZN1C1fEi`, `_ZN1D1mEi`.
- Important assembler/directive data: `.module.flags = !{!6, !7}' >> %t1_regular.ll`.
- FileCheck namespaces: `REMARK`, `VALIDATE`, `CHECK-COMMON-IR`.

## Control Flow
- The lit flow has 19 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt --thinlto-bc -o %t1.o %s`
- Command sample: `opt --thinlto-bc --thinlto-split-lto-unit -o %t1_hybrid.o %s`
- Command sample: `cat %s > %t1_regular.ll`
- Command sample: `echo '!llvm.module.flags = !{!6, !7}' >> %t1_regular.ll`
- Command sample: `echo '!6 = !{i32 1, !"ThinLTO", i32 0}' >> %t1_regular.ll`
- Additional commands cover alternate modes or negative cases; 14 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `save-temps`, `ThinLTO option`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `cat`, `echo`, `ld.lld`, `FileCheck`, `llvm-dis`.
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
- Build/test signal is successful execution of all 19 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `REMARK`, `VALIDATE`, `CHECK-COMMON-IR`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
