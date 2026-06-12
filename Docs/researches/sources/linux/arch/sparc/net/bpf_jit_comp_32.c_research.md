# Research: sources/linux/arch/sparc/net/bpf_jit_comp_32.c

## Purpose
Implements the SPARC32 classic BPF JIT compiler that translates `struct sock_filter` programs into executable SPARC v8 code.

## Important APIs/Data Structures
- Main entry points: `bpf_jit_compile()` and `bpf_jit_free()`.
- Core machinery includes the instruction-encoding macros, register helpers like `emit_loadimm()` and `emit_branch()`, the `SEEN_*` feature flags, and the per-instruction `addrs[]` relocation table.

## Control Flow
- `bpf_jit_compile()` runs multiple passes: it first estimates instruction addresses, then repeatedly emits prologue, translated instructions, and epilogue until the generated size converges.
- During translation it tracks whether the program uses X, packet data, or scratch memory, then selects helper-call sequences, stack setup, and cleanup code accordingly.
- Once the final size stabilizes it allocates executable memory, copies emitted instructions into the final image, and optionally dumps the result.

## Dependencies
- Depends on classic BPF opcodes, skb field offsets, `execmem` allocation, cache flushing, and the helper labels from `bpf_jit_asm_32.S`.

## Integration Points
- Produces the JIT image used by classic packet filters on SPARC32 when `CONFIG_BPF_JIT` is enabled.

## Risks
- The pass-convergence logic, branch fixups, and helper-call ABI assumptions all have to match exactly or the generated program will be subtly wrong.
- The backend gives up on unsupported instruction shapes by falling back to interpretation, so coverage gaps can be configuration- and filter-dependent.

## Test/Build Signals
- Build signals include successful executable-memory and cache-flush linkage.
- Runtime signals are successful convergence within the pass limit, valid `bpf_jit_dump()` output when debugging is enabled, and correct filter behavior under JIT execution.
