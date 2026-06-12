# Research: sources/linux/arch/riscv/net/bpf_jit_core.c

## Purpose
This file is the common driver for the RISC-V BPF JIT compilers. It manages multi-pass offset convergence, code-image allocation, final emission, exception-table placement, publish/finalize steps, and eventual teardown of JITed programs.

## Important APIs/Data Structures
The main entry point is `bpf_int_jit_compile()`. Supporting pieces include `build_body()`, `bpf_jit_needs_zext()`, `bpf_jit_alloc_exec_limit()`, `bpf_arch_text_copy()`, `bpf_arch_text_invalidate()`, and `bpf_jit_free()`. It operates on `struct rv_jit_data` and `struct rv_jit_context` from `bpf_jit.h`.

## Control Flow
`bpf_int_jit_compile()` first checks whether JIT is requested, then allocates or reuses per-program JIT data. On the first pass it records arena VM base values, allocates the offset table, does a dry body build to discover shape, seeds pessimistic offsets, and iterates until prologue/body/epilogue length converges. Once lengths stabilize, it allocates a packed RW/RX image pair, optionally reserves extable space, and reruns convergence now that final addresses are known. The final pass emits the actual machine code, optionally dumps it, finalizes the packed image, sets `prog->bpf_func`, `prog->jited`, and `prog->jited_len`, and converts offsets to byte units for line-info publication. Error paths free the packed image and temporary state. `bpf_jit_free()` finalizes any partially built packed image if needed, frees the binary pack, and releases the program.

## Dependencies
The file depends on generic BPF JIT infrastructure, binary pack allocation/finalization helpers, architecture text patching via `patch_text_nosync()`/`patch_text_set_nosync()`, `text_mutex`, and the backend hooks `bpf_jit_emit_insn()`, `bpf_jit_build_prologue()`, and `bpf_jit_build_epilogue()`.

## Integration Points
This is the glue between generic BPF JIT orchestration and the RV32/RV64 emitters. It also connects to kallsyms/linfo publication, packed executable memory management, architecture text copying, and cleanup of JITed BPF programs.

## Risks
Convergence mistakes are a major risk: if the backend’s size estimates never stabilize, compilation fails after 32 passes. There is also delicate state around the dual RW/RX image buffers and around subprogram recompilation (`extra_pass`) where partially initialized JIT data may persist across calls. Error cleanup must preserve program state consistency.

## Test/Build Signals
Visible signals include convergence success, `bpf_jit_dump()` output when enabled, and error logs such as “image did not converge.” The file also exposes the architecture’s executable-memory limit and text-copy helpers, which are indirect build/runtime integration points.
