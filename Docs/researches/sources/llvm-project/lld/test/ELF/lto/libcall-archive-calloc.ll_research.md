# Research: sources/llvm-project/lld/test/ELF/lto/libcall-archive-calloc.ll

## Purpose
`libcall-archive-calloc.ll` is a lit regression test for compiler-emitted libcalls and archive extraction. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `NM`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: malloc+memset references can be combined to a calloc reference.; Test that we extract calloc defined in a lazy bitcode file to satisfy; possible references from LTO generated object files..

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `dso_local inference`, `LLVM IR module syntax`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `split-file`, `llvm-as`, `llvm-mc`, `ld.lld`, `llvm-dis`, `opt`, `FileCheck`, `llvm-nm`.
- Notable symbols and labels: `foo`, `entry`, `_start`, `malloc`, `llvm.memset.p0.i64`, `calloc`, `memset`.
- FileCheck namespaces: `CHECK`, `NM`.

## Control Flow
- The lit flow has 7 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && split-file %s %t && cd %t`
- Command sample: `llvm-as a.ll -o a.bc`
- Command sample: `llvm-as calloc.ll -o calloc.bc`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 lib.s -o lib.o`
- Command sample: `ld.lld -u foo a.bc --start-lib calloc.bc lib.o --end-lib -o t --save-temps`
- Additional commands cover alternate modes or negative cases; 2 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `save-temps`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`, `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `split-file`, `llvm-as`, `llvm-mc`, `ld.lld`, `llvm-dis`, `opt`, `FileCheck`.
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
- Build/test signal is successful execution of all 7 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `NM`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
