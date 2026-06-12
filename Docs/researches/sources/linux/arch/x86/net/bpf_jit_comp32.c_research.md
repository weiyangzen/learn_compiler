# Research: sources/linux/arch/x86/net/bpf_jit_comp32.c

## Purpose
This file is the 32-bit x86 eBPF JIT backend. It converts verified BPF programs into IA-32 machine code, using stack-backed register emulation for 64-bit BPF registers and dedicated helper emitters for 64-bit arithmetic, shifts, division, memory operations, calls, and tail calls.

## Important APIs/Data Structures
- `emit_code()` and the `EMIT*` macros provide byte emission and instruction-length tracking.
- `bpf2ia32[][]` maps each BPF register to either stack scratch offsets or a real IA-32 register pair.
- `struct jit_context` stores pass-level data such as cleanup targets.
- The many `emit_ia32_*()` helpers implement synthetic 64-bit operations on top of 32-bit hardware, including moves, ALU ops, byte swaps, shifts, multiply, divide/mod, and stack/register transfers.
- `emit_prologue()` and `emit_epilogue()` build and tear down the IA-32 frame layout described in the file header comments.
- `do_jit()` is the main per-pass translator.
- `bpf_int_jit_compile()` manages convergence, allocation, final emission, and publishing the JITed program.

## Control Flow
`bpf_int_jit_compile()` returns immediately when JITing is disabled, allocates a rough `addrs[]` table, and repeatedly calls `do_jit()` until the generated length stops shrinking. Once stable, it allocates executable memory with `bpf_jit_binary_alloc()`, emits the final image, optionally dumps it, and publishes `prog->bpf_func`, `prog->jited`, and `prog->jited_len` if the image can be made read-only.

`do_jit()` emits the function prologue, then iterates through each BPF instruction. It derives whether source and destination operands live in real registers or stack scratch slots and dispatches through a large opcode switch. Simple 32-bit operations can sometimes use single IA-32 instructions, but full 64-bit behavior is usually synthesized through helper emitters that operate on low/high halves. The pass also emits helper and kfunc calls, loads/stores, jumps, tail calls, cleanup handling, and the epilogue.

## Dependencies
- Depends on the generic BPF program and verifier structures from `linux/filter.h` and `linux/bpf.h`.
- Uses x86 cache flush, memory permission, and speculation-control facilities from `asm/cacheflush.h`, `asm/set_memory.h`, and `asm/nospec-branch.h`.
- Uses low-level helper symbol information via `asm/asm-prototypes.h`.
- Assumes the kernel BPF core has already verified program legality, stack depth, helper targets, and zero-extension requirements.

## Integration Points
- Implements `bpf_int_jit_compile()` for 32-bit x86 kernels.
- Exposes `bpf_jit_needs_zext()` so the verifier or core can account for backend zero-extension expectations.
- Advertises kfunc-call support through `bpf_jit_supports_kfunc_call()`.
- Integrates with executable-memory allocation and lock-down helpers through the generic BPF JIT binary API.

## Risks
- The backend has to emulate 64-bit semantics on 32-bit hardware; bugs in paired low/high-half manipulation can silently corrupt arithmetic or control flow.
- Because most BPF registers live in stack scratch space, frame-layout mistakes can corrupt temporaries, arguments, or tail-call counters.
- Convergence still depends on address estimation and stable instruction sizing; a mismatch between estimated and final lengths triggers the `proglen != oldproglen` failure path.
- The code assumes verifier-provided invariants such as `verifier_zext`; mismatches between verifier expectations and emitted code can surface as subtle ABI breakage.

## Test/Build Signals
- This file is the IA-32 implementation of `bpf_int_jit_compile()`, so successful compilation signals that the 32-bit x86 BPF JIT path is wired in.
- The emitted frame layout and scratch-size constants are explicit build-time signals of the backend ABI.
- Runtime diagnostics include pass convergence, `bpf_jit_dump()` output when enabled, and absence of the `pr_err("bpf_jit: proglen...")` mismatch path.
- Presence of `bpf_jit_needs_zext()` and kfunc-call support functions indicates coordination points with verifier and helper-call logic.
