# Research: sources/linux/arch/arc/net/bpf_jit_arcv2.c

## Purpose
Implements the ARCv2 backend for eBPF JIT compilation by mapping BPF virtual registers and instructions onto ARC machine code emission routines.

## Important APIs/Data Structures
- `bpf2arc[][2]` maps each BPF register to one or two ARC registers, including a temporary JIT-only register pair.
- Low-level emitters (`arc_mov_*`, `arc_ld/st_*`, `arc_add/sub/...`, `arc_bcc`, `arc_b`) produce encoded ARC instructions and report their size.
- Backend-facing APIs declared in `bpf_jit.h` cover register moves, ALU operations, loads/stores, frame handling, jump feasibility, jump generation, function calls, and endian swaps.
- Jump templates are encoded in `arcv2_64_jccs` and `arcv2_32_jmps`.

## Control Flow
- The file is structured in layers: raw instruction encoders, BPF-register-aware packers, 32/64-bit arithmetic and logic translators, frame/call/return helpers, and jump validators/generators.
- Many functions support both sizing and emission passes by accepting `buf == NULL` and returning only the emitted byte count.
- Memory accesses first pass through `adjust_mem_access()` to materialize large offsets in a temporary register.
- Function calls preserve ARC ABI requirements, including stack-passing of the fifth argument and explicit return-value remapping between ARC ABI registers and BPF `R0`.
- 64-bit jumps expand into multi-instruction compare/branch templates, while 32-bit jumps use direct compare/tst plus a single conditional branch.

## Dependencies
- Built only for `CONFIG_ISA_ARCV2` with `CONFIG_BPF_JIT`.
- Depends on generic BPF instruction semantics and the shared JIT core expecting this backend contract.
- Assumes ARCv2 ABI details for argument registers, callee-saved registers, frame pointer usage, and `blink` handling.

## Integration Points
- Consumed by `bpf_jit_core.o` through the interface declared in `bpf_jit.h`.
- The generated code must interoperate correctly with native ARC kernel functions when external helper calls are emitted.

## Risks
- The backend must keep sizing and emission perfectly consistent; several fixed-size immediate helpers exist solely to avoid pass divergence.
- 64-bit arithmetic, shifting, and jump lowering are algorithmically dense and sensitive to signedness rules.
- ABI conformance is critical: wrong save/restore masks, arg5 stack handling, or return-value remapping would break helper calls or nested BPF calls.

## Test/Build Signals
- Build signals include successful compilation alongside the generic BPF JIT core and ARCv2-only Kconfig gating.
- Runtime validation should cover helper calls, 32/64-bit ALU ops, memory accesses with large offsets, conditional jumps, and endian-conversion instructions in JITed BPF programs.
