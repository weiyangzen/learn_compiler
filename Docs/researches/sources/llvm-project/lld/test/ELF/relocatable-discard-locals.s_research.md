# Research: sources/llvm-project/lld/test/ELF/relocatable-discard-locals.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; relocatable link output; ELF relocation handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 7 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `text`, `gc`, `.rodata.str1.1`.
- Symbols/labels: `_start`, `unused`, `used`, `unused_gc`.
- Relocations/modifiers: `R_X86_64_PC32`, `R_X86_64_PLT32`; `@plt`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64 -save-temp-labels %s -o %t.o; ld.lld -r --discard-locals %t.o -o %tlocal.ro; llvm-readelf -s %tlocal.ro | FileCheck --check-prefix=DISCARD-LOCALS %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 7.
- FileCheck-style expectation count: 0.
- declared check prefixes: `DISCARD-ALL`, `DISCARD-LOCALS`, `REL`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
