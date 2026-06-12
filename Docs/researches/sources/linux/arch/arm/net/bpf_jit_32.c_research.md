# Research: sources/linux/arch/arm/net/bpf_jit_32.c

## Purpose
This file implements the 32-bit ARM just-in-time compiler for eBPF programs. It translates verifier-approved eBPF bytecode into ARM instructions, manages register/stack mappings, emits prologue/epilogue code, allocates executable images, and exposes the architecture JIT entry point.

## Important APIs/Data Structures
- `struct jit_ctx` is the central compilation state: it tracks the source program, current output index, prologue/epilogue sizes, CPU architecture, offset table, target buffer, stack size, and ARMv5 literal-pool bookkeeping.
- `bpf2a32` maps eBPF virtual registers onto pairs of ARM registers or scratch-stack slots, reflecting the 64-bit eBPF register model on a 32-bit ISA.
- Emission helpers include `_emit`, `emit`, immediate encoders, load/store constructors, register materialization helpers, ALU/shift/load/store builders, and helper-call wrappers.
- `build_prologue`, `build_epilogue`, `build_insn`, `build_body`, `validate_code`, `bpf_jit_needs_zext`, and `bpf_int_jit_compile` define the main external behavior.
- Local arithmetic wrappers like `jit_udiv32`, `jit_mod64`, etc. provide helper-call-safe division/modulo implementations across ABI/toolchain variations.

## Control Flow
- `bpf_int_jit_compile` first checks `prog->jit_requested`, allocates an offset table, and performs a dry run (`build_body`) to compute instruction counts, branch offsets, and stack requirements.
- After the dry run it computes prologue/epilogue sizes, allocates executable memory via `bpf_jit_binary_alloc`, resets the context to the real output buffer, then emits the prologue, translated body, and epilogue.
- `build_insn` is the large dispatcher that handles eBPF ALU, shifts, moves, loads/stores, byte swaps, jumps, helper calls, tail calls, exits, and immediate loads by selecting ARM emission helpers and temporary-register strategies.
- `validate_code` rejects any unresolved fault-fill opcodes, then the final image has its I-cache flushed, may be dumped for debugging, is marked read-only, and is installed into `prog->bpf_func`.
- Unsupported cases like atomic ops or pseudo calls fall back to the interpreter via negative return codes.

## Dependencies
- Includes Linux BPF/verifier/networking headers plus ARM-specific headers for cache flush, opcodes, HWCAP, and system information.
- Depends on the macro and instruction-constructor definitions in [`sources/linux/arch/arm/net/bpf_jit_32.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/net/bpf_jit_32.h).
- Behavior varies with `CONFIG_FRAME_POINTER`, `__LINUX_ARM_ARCH__`, and global `bpf_jit_enable` settings.

## Integration Points
- Exports `bpf_int_jit_compile` and `bpf_jit_needs_zext`, which the generic eBPF JIT infrastructure calls on ARM.
- Uses generic helpers such as `bpf_jit_binary_alloc`, `bpf_jit_dump`, verifier metadata in `prog->aux`, and helper call base `__bpf_call_base`.
- Depends on instruction encodings/macros from the header file and on executable-memory/cache-flush services from the ARM architecture layer.

## Risks
- The register mapping and 64-bit emulation strategy are intricate; a small mistake can silently miscompile valid eBPF programs.
- Many control-flow offsets are computed during a dry run and consumed during final emission, so offset bookkeeping bugs are dangerous.
- Unsupported opcodes deliberately fall back to interpretation; broadening support without matching verifier/runtime assumptions is risky.
- The file spans ARMv5-to-v7 concerns, frame-pointer ABI differences, and literal-pool constraints, increasing maintenance complexity.

## Test/Build Signals
- Build signals include successful compilation across ARM architecture levels and configurations with/without frame pointers.
- Runtime signals are successful JIT compilation, correct execution of translated BPF programs, correct helper/tail-call behavior, and clean `validate_code` results.
- Practical coverage comes from the kernel BPF selftests on ARM and from interpreter fallback remaining functional for unsupported opcodes.

