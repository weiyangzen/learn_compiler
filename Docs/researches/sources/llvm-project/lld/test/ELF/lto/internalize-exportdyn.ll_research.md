# Research: sources/llvm-project/lld/test/ELF/lto/internalize-exportdyn.ll

## Purpose
`internalize-exportdyn.ll` is a lit regression test for LTO symbol internalization. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `DSO`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: --- a.ll; Test comdat symbols that are prevailing in this module and non-prevailing in the other module.; linkonce_odr in this module and external in the other module..

## Important APIs and Data Structures
- Primary exercised mechanisms: `dynamic symbol export`, `save-temps pipeline artifacts`, `shared object output`, `PIE output`, `unnamed address semantics`, `dso_local inference`, `COMDAT selection`, `LLVM IR module syntax`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `split-file`, `llvm-as`, `llvm-mc`, `ld.lld`, `llvm-dis`, `FileCheck`.
- Notable symbols and labels: `c`, `g`, `u_c`, `u_g`, `lu_c`, `lu_g`, `lib`, `_start`, `foo`, `bar`, `zed`, `zed2`, `bah`, `baz`.
- FileCheck namespaces: `CHECK`, `DSO`.

## Control Flow
- The lit flow has 8 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && split-file %s %t && cd %t`
- Command sample: `llvm-as a.ll -o a.bc`
- Command sample: `llvm-as %p/Inputs/internalize-exportdyn.ll -o b.bc`
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 lib.s -o lib.o`
- Command sample: `ld.lld a.bc b.bc lib.o -o out --export-dynamic -save-temps -pie`
- Additional commands cover alternate modes or negative cases; 3 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `PIE link`, `save-temps`, `export dynamic`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`, `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/internalize-exportdyn.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `split-file`, `llvm-as`, `llvm-mc`, `ld.lld`, `llvm-dis`, `FileCheck`.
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
- Build/test signal is successful execution of all 8 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `DSO`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
