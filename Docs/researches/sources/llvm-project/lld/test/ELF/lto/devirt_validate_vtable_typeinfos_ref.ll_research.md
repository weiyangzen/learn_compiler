# Research: sources/llvm-project/lld/test/ELF/lto/devirt_validate_vtable_typeinfos_ref.ll

## Purpose
`devirt_validate_vtable_typeinfos_ref.ll` is a lit regression test for whole-program devirtualization and vtable/type metadata. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `CHECK-IR`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Common artifacts; Native objects can contain only a reference to the base type infos if the base declaration has no key functions.; Because of that, --lto-validate-all-vtables-have-type-infos needs to query for the type info symbol inside native files rather than the.

## Important APIs and Data Structures
- Primary exercised mechanisms: `whole-program visibility`, `save-temps pipeline artifacts`, `assume intrinsic`, `type metadata`, `unnamed address semantics`, `dso_local inference`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `opt`, `cat`, `echo`, `llvm-as`, `ld.lld`, `FileCheck`, `llvm-dis`.
- Notable symbols and labels: `_ZTV1A`, `_ZTS1A`, `_ZTI1A`, `_ZN1A3fooEv`, `entry`, `_Z3barP1A`, `llvm.public.type.test`, `llvm.assume`, `main`, `_ZN1AC2Ev`, `_Z3bazv`.
- Important assembler/directive data: `.module.flags = !{!2, !3}' >> %t1_regular.ll`.
- FileCheck namespaces: `CHECK`, `CHECK-IR`.

## Control Flow
- The lit flow has 15 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt --thinlto-bc -o %t1.o %s`
- Command sample: `opt --thinlto-bc --thinlto-split-lto-unit -o %t1_hybrid.o %s`
- Command sample: `cat %s > %t1_regular.ll`
- Command sample: `echo '!llvm.module.flags = !{!2, !3}' >> %t1_regular.ll`
- Command sample: `echo '!2 = !{i32 1, !"ThinLTO", i32 0}' >> %t1_regular.ll`
- Additional commands cover alternate modes or negative cases; 10 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `save-temps`, `ThinLTO option`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/devirt_validate_vtable_typeinfos_ref.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `cat`, `echo`, `llvm-as`, `ld.lld`, `FileCheck`, `llvm-dis`.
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
- Expected output is verified by FileCheck prefixes: `CHECK`, `CHECK-IR`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
