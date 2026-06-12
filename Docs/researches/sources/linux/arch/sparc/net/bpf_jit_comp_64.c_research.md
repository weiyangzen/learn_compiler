# Research: sources/linux/arch/sparc/net/bpf_jit_comp_64.c

## Purpose
Implements the SPARC64 eBPF JIT compiler, including register mapping, instruction selection, prologue and epilogue generation, tail-call support, and final image materialization.

## Important APIs/Data Structures
- Main entry point: `bpf_int_jit_compile()`.
- Important structures and helpers: `struct jit_ctx`, `struct sparc64_jit_data`, `build_prologue()`, `build_body()`, `build_epilogue()`, `emit_tail_call()`, and the many `emit_*()` instruction constructors.

## Control Flow
- The compiler allocates a `jit_ctx`, seeds rough offsets, and performs repeated passes until the encoded size stabilizes.
- `build_prologue()` reserves stack space and initializes the execution ABI, `build_body()` translates each eBPF instruction, and `build_epilogue()` returns the value in the expected SPARC register window.
- For function JITs it may keep temporary state for an extra pass before locking the final image read-only and publishing `prog->bpf_func`.

## Dependencies
- Depends on eBPF verifier metadata, module-loader or BPF binary allocation helpers, icache flush support, and the SPARC64 instruction-encoding constants from `bpf_jit_64.h`.

## Integration Points
- Supplies native execution for eBPF programs on SPARC64, including subprogram and tail-call aware code generation.

## Risks
- This backend carries more state than the 32-bit classic JIT: offset convergence, temporary-register tracking, tail-call stack slots, and function extra-pass handling can all create hard-to-reproduce miscompilations.
- The emitted code must preserve SPARC64 save/restore, stack bias, and BPF ABI expectations simultaneously.

## Test/Build Signals
- Build signals include successful linkage against the BPF JIT binary allocator and icache flush helpers.
- Runtime signals are pass convergence, correct `jited_len`, stable tail-call behavior, and successful read-only locking of finalized images.
