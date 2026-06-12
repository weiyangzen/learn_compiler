# Research: sources/linux/arch/powerpc/net/bpf_jit_comp32.c

## Purpose
- Implements the 32-bit PowerPC-specific eBPF JIT backend: register mapping, stack layout, prologue/epilogue generation, helper-call emission, tail-call emission, and instruction-by-instruction lowering from eBPF to PPC32.
- Special-cases 64-bit eBPF arithmetic using register pairs and handles PPC32-only constraints such as limited helper-call reach and lack of some 64-bit atomic operations.

## Important APIs/Data Structures
- `bpf_jit_init_reg_mapping()`, `bpf_jit_realloc_regs()`, `bpf_jit_build_prologue()`, `bpf_jit_build_epilogue()`, and `bpf_jit_emit_func_call_rel()` provide the backend hooks called by `bpf_jit_comp.c`.
- `bpf_jit_build_body()` is the main instruction selector and emitter for PPC32 eBPF programs.
- `prepare_for_fsession_fentry()` and `store_func_meta()` support the shared trampoline builder's stack-frame conventions on 32-bit systems.

## Control Flow
- The backend first maps BPF virtual registers onto PPC registers or register pairs, then optionally compacts nonvolatile usage into volatile registers when helper-call constraints allow it.
- Prologue generation reserves a stack frame, initializes tail-call count state, saves the needed nonvolatile registers, and seeds the BPF frame pointer; epilogue generation restores that state and appends the shared fentry stubs.
- The body walker translates each eBPF opcode into one or more PPC32 instructions, including explicit high/low-word handling for 64-bit values, extable-aware `BPF_PROBE_MEM` loads, and tail-call sequences that jump directly into the callee's post-prologue body.

## Dependencies
- Depends on the shared front-end in `bpf_jit_comp.c`, emission helpers in `bpf_jit.h`, and generic BPF helper address resolution and verifier metadata.
- Uses many PowerPC 32-bit opcode helpers and assumes the stack and ABI rules documented at the top of the file.

## Integration Points
- Selected by `net/Makefile` when `BITS` resolves to 32, always paired with the shared JIT front-end.
- Its emitted instruction stream must satisfy sizing assumptions made by the shared multi-pass compiler and trampoline builder.

## Risks
- This backend is dense and hand-optimized; many operations on 64-bit eBPF values are decomposed into high/low-word sequences where a single carry or sign-extension bug changes semantics subtly.
- Several features are intentionally unsupported on PPC32, such as 64-bit divide/mod by register and 64-bit atomic ops; unsupported opcodes must be rejected cleanly to avoid wrong-code generation.
- The file contains at least one suspicious expression in the immediate-mask path (`ffs(i)` inside an `imm`-driven check), which is a maintainability and possible correctness hazard if that branch is exercised.

## Test/Build Signals
- Unsupported opcodes or impossible lowering paths report `-EOPNOTSUPP` or `-EINVAL`, which are direct signals surfaced during JIT compilation.
- Build selection is explicit through `net/Makefile`, and the file participates only when `CONFIG_BPF_JIT` is enabled on PPC32.
- There are no local tests; meaningful validation comes from running the kernel BPF selftests with JIT enabled on 32-bit PowerPC and checking tail calls, helper calls, probe-memory loads, and arithmetic edge cases.
