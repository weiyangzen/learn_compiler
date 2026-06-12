# Research: sources/llvm-project/lld/test/ELF/lto/x86-64-global-offset-table.ll

## Purpose
`x86-64-global-offset-table.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `TRACE`, `CHECK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: LTO-generated relocatable files may reference _GLOBAL_OFFSET_TABLE_ while; the IR does not mention _GLOBAL_OFFSET_TABLE_.; Test that there is no spurious "undefined symbol" error..

## Important APIs and Data Structures
- Primary exercised mechanisms: `PIE output`, `dso_local inference`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `split-file`, `opt`, `cat`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-as`.
- Notable symbols and labels: `i`, `_start`, `entry`, `_GLOBAL_OFFSET_TABLE_`, `ref`.
- Important assembler/directive data: `.module.flags = !{!0, !1, !2, !3}`.
- FileCheck namespaces: `TRACE`, `CHECK`.

## Control Flow
- The lit flow has 11 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && split-file %s %t && cd %t`
- Command sample: `opt -module-summary b.ll -o b.bc`
- Command sample: `cat a.ll medium.ll | opt -module-summary - -o medium.bc`
- Command sample: `ld.lld -pie --no-relax medium.bc b.bc -o medium`
- Command sample: `llvm-objdump -dt medium | FileCheck %s`
- Additional commands cover alternate modes or negative cases; 6 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `PIE link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `split-file`, `opt`, `cat`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-as`.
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
- Build/test signal is successful execution of all 11 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `TRACE`, `CHECK`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
