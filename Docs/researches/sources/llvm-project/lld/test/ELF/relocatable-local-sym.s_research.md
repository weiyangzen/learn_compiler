# Research: sources/llvm-project/lld/test/ELF/relocatable-local-sym.s

## Purpose
This lit assembly test verifies relocatable link output; ELF relocation handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.nonalloc`, `.data`.
- Symbols/labels: `ifunc`, `resolver`.
- Relocations/modifiers: `R_386_32`, `R_X86_64_32`; `@gnu_indirect_function`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld -r -o %t %t.o %t.o; llvm-readelf -r -x .nonalloc %t | FileCheck --check-prefix=RELA %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `i686`, `x86_64`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 0.
- declared check prefixes: `REL`, `RELA`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- target triples: `i686`, `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
