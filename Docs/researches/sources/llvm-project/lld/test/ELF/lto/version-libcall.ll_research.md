# Research: sources/llvm-project/lld/test/ELF/lto/version-libcall.ll

## Purpose
`version-libcall.ll` is a lit regression test for compiler-emitted libcalls and archive extraction. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `LIST`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: The LTO code generator may create references which will fetch lazy symbols.; Test that version script local: directives can change the binding of such; symbols to STB_LOCAL. This is a bit complex because the LTO code generator.

## Important APIs and Data Structures
- Primary exercised mechanisms: `dynamic-list export control`, `version-script export control`, `shared object output`, `PIE output`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `echo`, `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`.
- Notable symbols and labels: `llvm.udiv.fix.i64`, `foo`.
- FileCheck namespaces: `CHECK`, `LIST`.

## Control Flow
- The lit flow has 14 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t.bc`
- Command sample: `echo '.globl __udivti3; __udivti3:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o`
- Command sample: `echo '{ global: foo; local: __udivti3; };' > %t.exact.ver`
- Command sample: `ld.lld -shared --version-script %t.exact.ver %t.bc --start-lib %t1.o --end-lib -o %t.exact.so`
- Command sample: `llvm-nm %t.exact.so | FileCheck %s`
- Additional commands cover alternate modes or negative cases; 9 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `PIE link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`, `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `echo`, `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`.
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
- Build/test signal is successful execution of all 14 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `LIST`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
