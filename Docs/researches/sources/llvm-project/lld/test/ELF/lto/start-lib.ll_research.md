# Research: sources/llvm-project/lld/test/ELF/lto/start-lib.ll

## Purpose
`start-lib.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `TEST1`, `TEST2`, `TEST3`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `eager`, `_start`.
- FileCheck namespaces: `TEST1`, `TEST2`, `TEST3`.

## Control Flow
- The lit flow has 10 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t1.o`
- Command sample: `llvm-as %p/Inputs/start-lib1.ll -o %t2.o`
- Command sample: `llvm-as %p/Inputs/start-lib2.ll -o %t3.o`
- Command sample: `llvm-as %p/Inputs/eager.ll -o %t-eager.o`
- Command sample: `ld.lld -shared -o %t3 %t1.o %t2.o %t3.o %t-eager.o`
- Additional commands cover alternate modes or negative cases; 5 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/start-lib1.ll`, `Inputs/start-lib2.ll`, `Inputs/eager.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `ld.lld`, `FileCheck`.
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
- Build/test signal is successful execution of all 10 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `TEST1`, `TEST2`, `TEST3`.
