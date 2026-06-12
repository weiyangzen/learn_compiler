# Research: sources/llvm-project/lld/test/ELF/lto/save-temps-eq.ll

## Purpose
`save-temps-eq.ll` is a lit regression test for LTO save-temps output naming and contents. The observable contract is encoded with FileCheck prefixes such as `UNSUPPORTED`, `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: This test is similar to llvm/test/ThinLTO/X86/selective-save-temps.ll; Unsupported on Windows due to difficulty with escaping "opt" across platforms.; lit substitutes 'opt' with /path/to/opt..

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `mkdir`, `opt`, `ld.lld`, `ls`, `cp`, `not`, `FileCheck`.
- Notable symbols and labels: `g`, `_start`.
- FileCheck namespaces: `UNSUPPORTED`, `CHECK`.

## Control Flow
- The lit flow has 61 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && mkdir %t && cd %t`
- Command sample: `mkdir all all2 all3 build subset subset2 && cd build`
- Command sample: `opt -thinlto-bc -o main.o %s`
- Command sample: `opt -thinlto-bc -o thin1.o %S/Inputs/thinlto.ll`
- Command sample: `ld.lld main.o thin1.o --save-temps -o %t/all/a.out`
- Additional commands cover alternate modes or negative cases; 56 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `relocatable link`, `save-temps`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`, `UNSUPPORTED: system-windows`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/thinlto.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `mkdir`, `opt`, `ld.lld`, `ls`, `cp`, `not`, `FileCheck`.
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
- Required lit gating is visible through: `REQUIRES: x86`, `UNSUPPORTED: system-windows`.
- Build/test signal is successful execution of all 61 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `UNSUPPORTED`, `CHECK`.
