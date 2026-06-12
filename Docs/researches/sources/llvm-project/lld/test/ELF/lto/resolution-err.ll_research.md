# Research: sources/llvm-project/lld/test/ELF/lto/resolution-err.ll

## Purpose
`resolution-err.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `UNSUPPORTED`, `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `not`, `ld.lld`, `FileCheck`, `rm`.
- Notable symbols and labels: `_start`.
- FileCheck namespaces: `UNSUPPORTED`, `CHECK`.

## Control Flow
- The lit flow has 5 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t.bc`
- Command sample: `touch %t.resolution.txt`
- Command sample: `chmod u-w %t.resolution.txt`
- Command sample: `not ld.lld -save-temps %t.bc -o %t 2>&1 | FileCheck -DMSG=%errc_EACCES %s`
- Command sample: `rm -f %t.resolution.txt`
- Covered link/output modes include: `save-temps`.

## Dependencies
- Lit constraints/directives: `UNSUPPORTED: system-windows`, `REQUIRES: non-root-user`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `not`, `ld.lld`, `FileCheck`, `rm`.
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
- Required lit gating is visible through: `UNSUPPORTED: system-windows`, `REQUIRES: non-root-user`.
- Build/test signal is successful execution of all 5 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `UNSUPPORTED`, `CHECK`.
