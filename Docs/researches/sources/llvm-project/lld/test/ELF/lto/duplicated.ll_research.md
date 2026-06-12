# Research: sources/llvm-project/lld/test/ELF/lto/duplicated.ll

## Purpose
`duplicated.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `CHECK2`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: --thinlto-index-only skips some passes. Test the error is present.; --undefined-glob g extracts %t/c.bc which causes a duplicate symbol error.; --- a.ll.

## Important APIs and Data Structures
- Primary exercised mechanisms: `ThinLTO index-only mode`, `LTO assembly output`, `shared object output`, `LLVM IR module syntax`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `split-file`, `llvm-as`, `llvm-mc`, `not`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `_start`, `f`, `g`.
- FileCheck namespaces: `CHECK`, `CHECK2`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && split-file %s %t`
- Command sample: `llvm-as %t/a.ll -o %t/a.bc`
- Command sample: `llvm-mc --triple=x86_64-unknown-linux-gnu -filetype=obj %t/b.s -o %t/b.o`
- Command sample: `llvm-as %t/c.ll -o %t/c.bc`
- Command sample: `not ld.lld %t/a.bc %t/a.bc -o /dev/null -shared 2>&1 | FileCheck %s`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `assembly emission`, `ThinLTO option`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `split-file`, `llvm-as`, `llvm-mc`, `not`, `ld.lld`, `FileCheck`.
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
- Build/test signal is successful execution of all 9 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `CHECK2`.
