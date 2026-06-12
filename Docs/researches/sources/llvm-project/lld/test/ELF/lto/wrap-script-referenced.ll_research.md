# Research: sources/llvm-project/lld/test/ELF/lto/wrap-script-referenced.ll

## Purpose
`wrap-script-referenced.ll` is a lit regression test for --wrap symbol interposition. The observable contract is encoded with FileCheck prefixes such as `FOO`, `WRAP-FOO`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Verify that the target of a wrap is kept by LTO's summary-based global dead; stripping if the original symbol is referenced by a linker script or --defsym; We need a module summary to trigger summary-based global stripping.

## Important APIs and Data Structures
- Primary exercised mechanisms: `symbol wrapping`, `shared object output`, `dso_local inference`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `rm`, `split-file`, `opt`, `echo`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Notable symbols and labels: `foo`, `bar`, `__wrap_foo`.
- FileCheck namespaces: `FOO`, `WRAP-FOO`.

## Control Flow
- The lit flow has 8 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `rm -rf %t && split-file %s %t`
- Command sample: `opt -module-summary -o %t/foo.bc %t/foo.ll`
- Command sample: `echo 'alias = __real_foo;' > %t/alias.script`
- Command sample: `ld.lld -shared -o %t/libalias_foo.so %t/foo.bc %t/alias.script --wrap foo`
- Command sample: `llvm-readelf --syms %t/libalias_foo.so | FileCheck --check-prefix=FOO %s`
- Additional commands cover alternate modes or negative cases; 3 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `rm`, `split-file`, `opt`, `echo`, `ld.lld`, `llvm-readelf`, `FileCheck`.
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
- Expected output is verified by FileCheck prefixes: `FOO`, `WRAP-FOO`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
