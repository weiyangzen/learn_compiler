# Research: sources/linux/arch/parisc/net/bpf_jit_core.c

## Purpose
This file provides the shared control plane for the PA-RISC eBPF JIT. It owns iterative offset convergence, executable image allocation, final code emission, extable placement, RO locking, icache flushing, and helper wrappers for 64-bit division routines used by generated code.

## Important APIs / Data Structures
`build_body()` walks `prog->insnsi`, calls `bpf_jit_emit_insn()`, records native offsets, and handles double-width immediate instructions. `bpf_int_jit_compile()` is the top-level entrypoint used by the kernel BPF subsystem. `struct hppa_jit_data` and `struct hppa_jit_context` are not defined here, but the file manipulates their lifetime and state extensively. `hppa_div64()` and `hppa_div64_rem()` expose libgcc-style division helpers to generated programs.

## Control Flow
If JIT is not requested, the function returns early. Otherwise it allocates or reuses JIT state, seeds optimistic offsets, iterates up to `NR_JIT_ITERATIONS` until instruction counts converge, allocates executable memory once size stabilizes, and then performs a final emit pass into the real buffer. After emission it optionally dumps code, locks the binary read-only, flushes icache, publishes `prog->bpf_func`, and fills JIT line info.

## Dependencies
It uses generic BPF infrastructure from `linux/bpf.h` and `linux/filter.h`, the PA-RISC shared header, memory allocation helpers, exception-table sizing, and executable-memory helpers like `bpf_jit_binary_alloc()` and `bpf_jit_binary_lock_ro()`.

## Integration Points
The file bridges generic kernel BPF JIT orchestration with the PA-RISC-specific emitters in `bpf_jit_comp32.c` and `bpf_jit_comp64.c`. It also integrates with verifier-provided metadata, extable handling, and debug facilities such as `bpf_jit_dump()`.

## Risks
Offset convergence failure aborts JIT compilation entirely. The multi-pass design means backend emitters must be stable across dry-run and final passes; any pass-sensitive state bug can produce wrong offsets or invalid branches. Cleanup also has to carefully distinguish first-pass and extra-pass paths to avoid leaving stale `jit_data`.

## Test / Build Signals
Build signals are successful linkage of the PA-RISC JIT objects and availability of the BPF binary-allocation helpers. Runtime signals include convergent offset computation, valid extable placement, and successful execution after RO protection and icache flush.
