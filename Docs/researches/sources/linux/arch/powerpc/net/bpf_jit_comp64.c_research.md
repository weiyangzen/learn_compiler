# Research: sources/linux/arch/powerpc/net/bpf_jit_comp64.c

## Purpose
Implements the 64-bit PowerPC eBPF JIT backend. It translates verified eBPF bytecode into PPC64 machine instructions, builds prologue/epilogue sequences, handles helper and kfunc calls, tail calls, exception-table backed probe accesses, atomic operations, and PowerPC-specific speculation barriers.

## Important APIs/data structures
- `struct codegen_context`: carries register mapping, stack sizing, seen-register flags, exception-boundary state, and output instruction index.
- `bpf_jit_init_reg_mapping()`: assigns eBPF virtual registers to PPC GPRs, including scratch and arena-private registers.
- `bpf_jit_build_prologue()`, `bpf_jit_build_body()`, `bpf_jit_build_epilogue()`: the three major code-generation stages.
- `bpf_jit_emit_func_call_rel()`: emits helper/kfunc/BPF-to-BPF calls with ABI- and relocation-aware PowerPC sequences.
- `bpf_jit_emit_tail_call()`: implements `BPF_TAIL_CALL` semantics and tail-call count propagation.
- `bpf_jit_emit_atomic_ops()` and `emit_atomic_ld_st()`: lower BPF atomic operations to PowerPC reservation/store-conditional or fenced load/store instructions.
- `arch_bpf_stack_walk()`: PowerPC-specific stack walker used by BPF stack-walking facilities.

## Control flow
- Register mapping is initialized first so later lowering can treat eBPF registers as physical PPC registers.
- Prologue generation decides whether a real stack frame is needed, sets up tail-call bookkeeping, optionally saves LR and non-volatile registers, and handles special exception-boundary/exception-callback cases.
- `bpf_jit_build_body()` walks every BPF instruction, records address mappings for branch fixups, marks used callee-saved registers, and lowers ALU, branch, load/store, atomic, helper-call, kfunc-call, and tail-call instructions.
- Probe-memory operations emit exception-table entries so faults recover into zeroing/fixup paths instead of crashing the kernel.
- Epilogue generation restores saved registers, tears down any frame, moves `BPF_REG_0` into ABI return register `r3`, and returns.

## Dependencies
- Depends on generic BPF JIT support from `bpf_jit.h` and kernel BPF helpers such as `bpf_jit_get_func_addr()`, `bpf_add_extable_entry()`, and BTF model lookup.
- Uses PowerPC instruction encoding helpers/macros (`PPC_RAW_*`, `PPC_LI64`, branch helpers) and ABI state from PACA/per-CPU data.
- Relies on architecture features such as ELF ABI v1/v2, PC-relative addressing support, private BPF stacks, and speculation-barrier feature probes.

## Integration points
- Integrates with the generic kernel BPF JIT pipeline through the exported backend hooks named `bpf_jit_*`.
- Helper and kfunc lowering must match PowerPC calling conventions and module/core-kernel function descriptor rules.
- Probe-memory and arena accesses integrate with exception-table machinery and verifier-generated instruction patterns.
- Tail calls depend on `struct bpf_array` / `struct bpf_prog` layout and the generic `MAX_TAIL_CALL_CNT` contract.

## Risks
- Large, architecture-specific instruction selection logic is sensitive to off-by-one address mapping errors, especially around multi-insn loads, branch fixups, and zext elision.
- Tail-call bookkeeping is subtle because main programs and subprograms store either a pointer or a count in the same stack slot.
- Exception-boundary/callback frame reuse is complex and easy to regress if stack layout assumptions change.
- Security behavior depends on runtime CPU/security feature checks; incorrect barrier emission could weaken Spectre mitigations or over-serialize hot paths.

## Test/build signals
- This file is large and self-contained, indicating it is the main PPC64 BPF JIT implementation rather than a thin wrapper.
- It compiles against PowerPC-specific headers for module loading, cache flush, probes, and security features, showing it is tightly coupled to the arch BPF JIT build.
- Presence of explicit error returns for unsupported opcodes, extable generation, and ABI branches suggests correctness is mostly validated through kernel BPF selftests and architecture build coverage rather than local unit tests.
