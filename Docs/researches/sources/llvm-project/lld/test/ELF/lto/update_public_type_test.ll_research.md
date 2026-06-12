# Research: sources/llvm-project/lld/test/ELF/lto/update_public_type_test.ll

## Purpose
`update_public_type_test.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `PUB`, `WPV`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that we RAUW llvm.public.type.test with either llvm.type.test when --lto-whole-program-visibility is specified, or with true otherwise..

## Important APIs and Data Structures
- Primary exercised mechanisms: `whole-program visibility`, `save-temps pipeline artifacts`, `type test intrinsic`, `assume intrinsic`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `opt`, `ld.lld`, `llvm-dis`, `FileCheck`.
- Notable symbols and labels: `llvm.public.type.test`, `llvm.assume`, `f`.
- FileCheck namespaces: `PUB`, `WPV`.

## Control Flow
- The lit flow has 5 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt --thinlto-bc -o %t.o %s`
- Command sample: `ld.lld %t.o -o %t2.o --save-temps`
- Command sample: `llvm-dis %t.o.3.import.bc -o - | FileCheck %s --check-prefix=PUB`
- Command sample: `ld.lld %t.o -o %t3.o --save-temps --lto-whole-program-visibility`
- Command sample: `llvm-dis %t.o.3.import.bc -o - | FileCheck %s --check-prefix=WPV`
- Covered link/output modes include: `save-temps`, `ThinLTO option`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-grtev4-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `ld.lld`, `llvm-dis`, `FileCheck`.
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
- Build/test signal is successful execution of all 5 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `PUB`, `WPV`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
