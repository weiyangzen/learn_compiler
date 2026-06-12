# Research: sources/llvm-project/lld/test/ELF/lto/tls-mixed.ll

## Purpose
`tls-mixed.ll` is a lit regression test for thread-local storage lowering and preservation.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Should not encounter TLS-ness mismatch for @foo.

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `LLVM IR module syntax`.
- Test tools/APIs: `llvm-as`, `llvm-mc`, `ld.lld`.
- Notable symbols and labels: `foo`.

## Control Flow
- The lit flow has 3 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t1.o`
- Command sample: `llvm-mc %p/Inputs/tls-mixed.s -o %t2.o -filetype=obj -triple=x86_64-pc-linux`
- Command sample: `ld.lld %t1.o %t2.o -o %t.so -shared`
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-pc-linux`, `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/tls-mixed.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `llvm-mc`, `ld.lld`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- Within LLD this maps to the ELF LTO pipeline, including symbol resolution before optimization, internalization/export policy, backend code generation, and optional ThinLTO index handling.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.
- LTO tests are sensitive to optimization pipeline changes, pass-manager defaults, summary metadata semantics, and save-temps filename conventions.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 3 logical `RUN:` command(s) under lit, including all FileCheck validations.
