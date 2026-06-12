# Research: sources/llvm-project/lld/test/ELF/lto/thin-archivecollision.ll

## Purpose
`thin-archivecollision.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `MOD2`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: d/out.lto.a.a(coll.o at 8).o out.lto.a.a(coll.o at 1916).o; Check we handle this case correctly even in presence of --whole-archive..

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `mkdir`, `opt`, `llvm-ar`, `ld.lld`, `llvm-nm`, `FileCheck`.
- Notable symbols and labels: `_start`, `entry`, `foo`, `blah`.
- FileCheck namespaces: `CHECK`, `MOD2`.

## Control Flow
- The lit flow has 14 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && mkdir %t && cd %t`
- Command sample: `mkdir d e`
- Command sample: `opt -module-summary %s -o b.bc`
- Command sample: `mkdir -p %t1 %t2`
- Command sample: `opt -module-summary %p/Inputs/thin1.ll -o d/coll.o`
- Additional commands cover alternate modes or negative cases; 9 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `save-temps`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-scei-ps4`.
- External test inputs referenced by this file: `Inputs/thin1.ll`, `Inputs/thin2.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `mkdir`, `opt`, `llvm-ar`, `ld.lld`, `llvm-nm`, `FileCheck`.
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
- Expected output is verified by FileCheck prefixes: `CHECK`, `MOD2`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
