# Research: sources/llvm-project/lld/test/ELF/lto/devirt_vcall_vis_localize.ll

## Purpose
`devirt_vcall_vis_localize.ll` is a lit regression test for whole-program devirtualization and vtable/type metadata. The observable contract is encoded with FileCheck prefixes such as `REMARK`, `CHECK-IR`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: If the vtable symbols are localized by a version script, devirtualization; can still happen.; Prevent the vtables from being dead code eliminated..

## Important APIs and Data Structures
- Primary exercised mechanisms: `whole-program visibility`, `version-script export control`, `save-temps pipeline artifacts`, `shared object output`, `type test intrinsic`, `assume intrinsic`, `type metadata`, `vcall visibility metadata`, `llvm.used retention`, `unnamed address semantics`.
- Test tools/APIs: `opt`, `echo`, `ld.lld`, `FileCheck`, `llvm-dis`.
- Notable symbols and labels: `_ZTV1A`, `_ZTV1B`, `llvm.used`, `_start`, `entry`, `llvm.type.test`, `llvm.assume`, `_ZN1A1fEi`, `_ZN1A1nEi`, `_ZN1B1fEi`.
- FileCheck namespaces: `REMARK`, `CHECK-IR`.

## Control Flow
- The lit flow has 6 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `opt --thinlto-bc -o %t1.o %s`
- Command sample: `opt --thinlto-bc -o %t2.o %S/Inputs/devirt_vcall_vis_shared_def.ll`
- Command sample: `echo '{ global: _start; local: *; };' > %t.ver`
- Command sample: `ld.lld %t1.o %t2.o -o %t.out --save-temps --lto-whole-program-visibility -shared -mllvm -pass-remarks=. 2>&1 | count 0`
- Command sample: `ld.lld %t1.o %t2.o -o %t.out --save-temps --lto-whole-program-visibility -shared --version-script=%t.ver -mllvm -pass-remarks=. 2>&1 | FileCheck %s --check-prefix=REMARK`
- Additional commands cover alternate modes or negative cases; 1 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `save-temps`, `ThinLTO option`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-grtev4-linux-gnu`.
- External test inputs referenced by this file: `Inputs/devirt_vcall_vis_shared_def.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `opt`, `echo`, `ld.lld`, `FileCheck`, `llvm-dis`.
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
- Build/test signal is successful execution of all 6 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `REMARK`, `CHECK-IR`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
