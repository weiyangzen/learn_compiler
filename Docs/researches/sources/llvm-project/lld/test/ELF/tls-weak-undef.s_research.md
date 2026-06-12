# Research: sources/llvm-project/lld/test/ELF/tls-weak-undef.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-weak-undef.s`. Source comments identify the scenario: # An undefined weak TLS symbol does not fetch a lazy definition. # Undefined TLS symbols arbitrarily resolve to 0. EXEC: leaq 16(%rax), %rdx. The checked contract includes relocation or access forms such as `R_X86_64_TPOFF32`, `TLS`.

## Important APIs/Data Structures
- assembler/source directives: `.tbss`, `.globl`, `.weak`.
- linker and tool options: `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--shared`, `-objdump`, `--no-print-imm-hex`, `--check-prefix=EXEC`, `--check-prefix=SHARED`, `--start-lib`, `--end-lib`, `-shared`, `--check-prefix=ERROR`.
- relocation/symbol access forms: `R_X86_64_TPOFF32`, `TLS`.
- ELF sections or synthetic sections referenced: `.tbss`.
- symbols, labels, or IR functions under test: `le`.
- embedded split-file inputs: `ledef.s`, `exec.s`, `shared.s`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/exec.s -o %texec.o; llvm-mc -filetype=obj -triple=x86_64 %t/shared.s -o %tshared.o; llvm-mc -filetype=obj -triple=x86_64 %t/ledef.s -o %tdef.o; ... (12 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `le`.
- FileCheck expectation groups include `EXEC`, `SHARED`, `ERROR`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `split-file`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 12; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
