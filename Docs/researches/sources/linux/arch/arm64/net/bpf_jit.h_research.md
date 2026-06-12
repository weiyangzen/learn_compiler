# Research: sources/linux/arch/arm64/net/bpf_jit.h

## Purpose
This header provides the ARM64 BPF JIT instruction-construction vocabulary. It wraps generic AArch64 instruction encoders in compact macros that describe branches, loads/stores, atomics, arithmetic, logic, barriers, PAC/BTI hints, and system-register reads in the form expected by the ARM64 BPF JIT compiler.

## Important APIs/Data Structures
- Register and width helpers: `A64_R`, `A64_FP`, `A64_SP`, `A64_VARIANT`, `A64_SIZE`.
- Branch macros: `A64_CBZ`, `A64_CBNZ`, `A64_B`, `A64_BL`, `A64_BR`, `A64_RET`, conditional-branch constants.
- Memory access macros: `A64_LDR*`, `A64_STR*`, pair push/pop forms, exclusive and acquire/release forms.
- Atomic/LSE helpers: `A64_STADD`, `A64_LDADDAL`, `A64_CASAL`, `A64_SWPAL`.
- Arithmetic/logical/bitfield helpers: `A64_ADD*`, `A64_SUB*`, `A64_MOV*`, `A64_LSL/LSR/ASR`, `A64_AND/ORR/EOR`, `A64_MUL`, `A64_UDIV`, `A64_SDIV`.
- Hint and barrier helpers: `A64_PACIASP`, `A64_AUTIASP`, `A64_BTI_*`, `A64_DMB_ISH`, `A64_ISB`, `A64_SB`.
- The backing dependency for all of these is `<asm/insn.h>` and its `aarch64_insn_gen_*` APIs.

## Control Flow
- This file has no runtime control flow of its own; its “flow” is macro expansion during compilation of the ARM64 BPF JIT.
- JIT code emits machine instructions by composing these macros, which pass canonicalized operands and variants into the generic instruction encoders.
- Several helpers hide architectural alias rules, for example `A64_MOV()` selecting `ADD #0` when `SP` is involved, or store-only LSE macros aliasing load-op encodings with `ZR`.

## Dependencies
- Strong dependency on `<asm/insn.h>` and the generic AArch64 instruction encoder implementation.
- Consumed by the ARM64 BPF JIT compiler sources selected by the local makefile.

## Integration Points
- This header is effectively the domain-specific language used by ARM64 BPF JIT code generation.
- It encapsulates architectural encoding details so the compiler logic can reason in terms of BPF lowering patterns rather than raw opcodes.
- PAC and BTI helpers connect the JIT to ARM64 control-flow hardening features.

## Risks
- Because these are macros, type/operand mistakes surface as malformed machine code rather than clean API failures.
- The header assumes the semantics of the generic instruction encoders; changes there can silently alter JIT output.
- Architectural edge cases such as `SP` handling, logical immediates, and LSE aliasing are centralized here, so regressions have wide blast radius across generated JIT code.

## Test/Build Signals
- The include guard and direct dependence on `<asm/insn.h>` are the key build relationships.
- Correctness is primarily validated indirectly by ARM64 BPF JIT compilation and runtime execution tests, not by standalone unit tests in this header.
- Presence of PAC/BTI and barrier macros signals that generated code is expected to track newer ARM64 hardening and ordering features.
