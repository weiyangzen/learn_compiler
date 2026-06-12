# Research: sources/llvm-project/lld/test/ELF/trace-symbols.s

## Purpose
This lit regression test covers link tracing and archive extraction diagnostics for `trace-symbols.s`. Source comments identify the scenario: Test -y symbol and -trace-symbol=symbol PREEMPT: trace-symbols.s.tmp1: definition of foo OBJECTRFOO: trace-symbols.s.tmp: reference to foo. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-symbols-foo-weak.s`, `-symbols-foo-strong.s`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.hidden`, `.globl`, `.type`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-symbols-foo-weak.s`, `-symbols-foo-strong.s`, `-shared`, `-f`, `-ar`, `-y`, `--check-prefix=PREEMPT`, `--implicit-check-not=foo`, `-trace-symbol`, `-trace-symbol=hsymbol`, `-check-prefix=OBJECTRFOO`, `-trace-symbol=common`, `-check-prefix=OBJECTDCOMMON`, `-check-prefix=OBJECTD1FOO`, `-check-prefix=REFLAST`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; %p/Inputs/trace-symbols-foo-weak.s -o %t1; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; ... (47 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `PREEMPT`, `PREEMPT-NEXT`, `OBJECTRFOO`, `OBJECTDCOMMON`, `OBJECTD1FOO`, `REFLAST`, `OBJECTD2FOO`, `FOO_AND_COMMON`, `SHLIBDCOMMON`, `SHLIBD2FOO`, `NO-SHLIBD2FOO-NOT`, `ARCHIVEDCOMMON-NOT`, `ARCHIVED1FOO`, `ARCHIVED2FOO`, `SHLIBDBAR`, `SHLIBRBAR`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `rm`.
- external fixture inputs referenced: `%p/Inputs/trace-symbols-foo-weak.s`, `%p/Inputs/trace-symbols-foo-strong.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Tracing paths for input file reporting, traced symbol reporting, and archive member extraction explanations.

## Risks
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 47; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
