# Research: sources/llvm-project/lld/test/ELF/relocatable-comdat.s

## Purpose
This lit assembly test verifies relocatable link output; COMDAT handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 12 `RUN` lines and 17 FileCheck-style expectations.
- Sections: `.rodata.bar`, `.rodata.foo`, `.text.bar`, `.text.foo`.
- Symbols/labels: `abc`.
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o; ld.lld -r a.o a.o -o a.ro`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `echo`, `rm`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 12.
- FileCheck-style expectation count: 17.
- declared check prefixes: `COMBINE`, `COMBINE-A`, `NO-RODATA`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `echo`, `rm`, `cd`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Name           Type     Address          Off    Size   ES Flg Lk    Inf   Al`.
