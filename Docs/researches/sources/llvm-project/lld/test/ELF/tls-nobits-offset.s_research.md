# Research: sources/llvm-project/lld/test/ELF/tls-nobits-offset.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-nobits-offset.s`. Source comments identify the scenario: # If a SHT_NOBITS section is the only section of a PT_TLS segment, # p_offset will be set to the sh_offset field of the section. Check we align # sh_offset to sh_addr modulo p_align, so that p_vaddr=p_offset (mod. The checked contract includes relocation or access forms such as `TLS`.

## Important APIs/Data Structures
- assembler/source directives: `.tbss`, `.p2align`, `.byte`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=aarch64`, `-readelf`, `-l`.
- relocation/symbol access forms: `TLS`.
- ELF sections or synthetic sections referenced: `.tbss`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o; ld.lld %t.o -o %t; llvm-readelf -S -l %t | FileCheck %s`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `aarch64`.
- target triples used: `aarch64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration Points
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 5.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
