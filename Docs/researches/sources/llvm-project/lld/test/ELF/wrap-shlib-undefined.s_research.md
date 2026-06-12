# Research: sources/llvm-project/lld/test/ELF/wrap-shlib-undefined.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-shlib-undefined.s`. Source comments identify the scenario: # foo is defined, then referenced in another object file. CHECK1: R_X86_64_JUMP_SLOT 0000000000000000 bar + 0 # --no-allow-shlib-undefined errors because __real_foo is not defined.. The checked contract includes relocation or access forms such as `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-foo.s`, `-foo.o`, `-shared`, `-soname=t.so`, `--soname=fixed`, `--wrap`, `-readelf`, `--check-prefix=CHECK1`, `--check-prefix=ERR`, `--wrap=foo`, `--dyn-syms`, `--check-prefix=CHECK2`, `--wrap=bar`.
- relocation/symbol access forms: `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.
- symbols, labels, or IR functions under test: `_start`, `foo`, `bar`, `__wrap_bar`.
- embedded split-file inputs: `main.s`, `call-foo.s`, `bar.s`, `wrap.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/main.s -o %t/main.o; llvm-mc -filetype=obj -triple=x86_64 %t/call-foo.s -o %t/call-foo.o; llvm-mc -filetype=obj -triple=x86_64 %t/bar.s -o %t/bar.o; ... (19 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `foo`, `bar`, `__wrap_bar`.
- FileCheck expectation groups include `CHECK1`, `CHECK1-NEXT`, `ERR`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-NEXT`, `CHECK4`, `CHECK4-NEXT`, `DYNSYM`, `ASM`, `DYNSYM-NEXT`, `ASM-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`, `split-file`, `rm`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 19; FileCheck/expectation lines mentioning CHECK: 18.
- Negative-link coverage: yes; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
