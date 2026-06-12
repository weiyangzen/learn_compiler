# Research: sources/llvm-project/lld/test/ELF/lto/undefined-puts.ll

## Purpose
`undefined-puts.ll` is a lit regression test for undefined and weak-undefined resolution. The observable contract is encoded with FileCheck prefixes such as `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that puts symbol is present in the dynamic symbol table and; there's a relocation for it..

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `unnamed address semantics`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `llvm-as`, `FileCheck`.
- Notable symbols and labels: `_start`, `printf`.
- FileCheck namespaces: `CHECK`.

## Control Flow
- The lit flow has 5 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc %p/Inputs/shared.s -o %t1.o -filetype=obj -triple=x86_64-unknown-linux`
- Command sample: `ld.lld %t1.o -o %t1.so -shared`
- Command sample: `llvm-as %s -o %t2.o`
- Command sample: `ld.lld %t1.so %t2.o -o %t`
- Command sample: `llvm-readobj --dyn-syms --dyn-relocations %t | FileCheck %s`
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux`, `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/shared.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `llvm-as`, `FileCheck`.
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
- Expected output is verified by FileCheck prefixes: `CHECK`.
