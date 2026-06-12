# Research: sources/llvm-project/lld/test/ELF/lto/wrap-2.ll

## Purpose
`wrap-2.ll` is a lit regression test for --wrap symbol interposition. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `JMP`, `CALL`, `BIND`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: This test verifies that --wrap works correctly for inter-module references to; the wrapped symbol, when LTO or ThinLTO is involved. It checks for various; combinations of bitcode and regular objects..

## Important APIs and Data Structures
- Primary exercised mechanisms: `symbol wrapping`, `shared object output`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `ld.lld`, `llvm-objdump`, `FileCheck`, `opt`.
- Notable symbols and labels: `bar`, `__real_bar`, `foo`.
- FileCheck namespaces: `CHECK`, `JMP`, `CALL`, `BIND`.

## Control Flow
- The lit flow has 24 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t1.bc`
- Command sample: `llvm-as %S/Inputs/wrap-bar.ll -o %t2.bc`
- Command sample: `ld.lld %t1.bc %t2.bc -shared -o %t.bc-bc.so -wrap=bar`
- Command sample: `llvm-objdump -d %t.bc-bc.so | FileCheck %s --check-prefixes=CHECK,JMP`
- Command sample: `llvm-readobj --symbols %t.bc-bc.so | FileCheck --check-prefix=BIND %s`
- Additional commands cover alternate modes or negative cases; 19 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/wrap-bar.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `ld.lld`, `llvm-objdump`, `FileCheck`, `opt`.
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
- Build/test signal is successful execution of all 24 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `JMP`, `CALL`, `BIND`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
