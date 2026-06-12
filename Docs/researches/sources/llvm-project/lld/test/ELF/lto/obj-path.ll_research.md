# Research: sources/llvm-project/lld/test/ELF/lto/obj-path.ll

## Purpose
`obj-path.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `NM`, `CHECK`, `NM3`, `CHECK1`, `CHECK2`, `EMPTY`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Test --lto-obj-path= for regular LTO.; Test --lto-obj-path= for ThinLTO.; With --thinlto-index-only, --lto-obj-path= creates just one file..

## Important APIs and Data Structures
- Primary exercised mechanisms: `ThinLTO index-only mode`, `LTO plugin option compatibility`, `save-temps pipeline artifacts`, `shared object output`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `split-file`, `mkdir`, `opt`, `ld.lld`, `llvm-nm`, `FileCheck`, `llvm-objdump`, `ls`, `not`.
- Notable symbols and labels: `g`, `f`, `entry`.
- Important assembler/directive data: `.text.f:`, `.text.g:`.
- FileCheck namespaces: `NM`, `CHECK`, `NM3`, `CHECK1`, `CHECK2`, `EMPTY`.

## Control Flow
- The lit flow has 33 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && split-file %s %t && cd %t`
- Command sample: `mkdir d`
- Command sample: `opt 1.ll -o 1.bc`
- Command sample: `opt 2.ll -o d/2.bc`
- Command sample: `rm -f objpath.o`
- Additional commands cover alternate modes or negative cases; 28 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `save-temps`, `ThinLTO option`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `split-file`, `mkdir`, `opt`, `ld.lld`, `llvm-nm`, `FileCheck`, `llvm-objdump`.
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
- Build/test signal is successful execution of all 33 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `NM`, `CHECK`, `NM3`, `CHECK1`, `CHECK2`, `EMPTY`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
