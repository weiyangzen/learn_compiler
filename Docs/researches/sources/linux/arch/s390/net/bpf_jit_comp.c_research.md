# Research: sources/linux/arch/s390/net/bpf_jit_comp.c

## Purpose
Implements the s390 eBPF JIT compiler, exception fixups for probe-style memory accesses, text hotpatch support, and BPF trampoline generation for fentry/fexit/fmod_ret and related features.

## Important APIs/Data Structures
- `struct bpf_jit`: central compilation state, tracking seen features/registers, instruction offsets, literal pools, exception count, and prologue/epilogue patch points.
- Large macro family `EMIT*` generates s390 machine instructions and literal-pool entries.
- Core JIT stages include prologue/epilogue emission, instruction translation, multi-pass sizing, allocation, and final RO locking.
- Exception support: `ex_handler_bpf()` plus `struct bpf_jit_probe` helpers for probe loads/stores/atomics.
- Text patching: `bpf_arch_text_poke()` and PLT helper `struct bpf_plt`.
- Trampoline generation: `struct bpf_tramp_jit`, `arch_prepare_bpf_trampoline()`, and `arch_bpf_trampoline_size()`.

## Control Flow
The main JIT runs multiple conservative sizing passes to stabilize branch offsets and literal-pool placement, then allocates executable memory and emits final code. Prologue generation saves needed registers, sets up the BPF frame, tail-call state, and literal pool base; epilogue restores registers and emits a patchable PLT no-op region. Probe-enabled memory ops surround faultable instructions with extable metadata so faults can zero registers and branch to fixups. The same file also builds BPF trampolines by laying out an s390 ABI-conforming stack frame, marshalling arguments into the BPF ABI, invoking attached programs, optionally calling the original function, and restoring state before returning or tail-branching.

## Dependencies
- Generic BPF core, verifier metadata, trampoline infrastructure, and executable-memory allocation.
- s390 instruction/facility specifics, cache flushing, text patching, extables, indirect-branch speculation thunks, and unwind support.
- The paired assembly helper `arch_bpf_timed_may_goto` is built from `bpf_timed_may_goto.S`.

## Integration Points
- Supplies the architecture backend for eBPF program JIT on s390.
- Exposes feature predicates such as support for kfunc calls, exceptions, arenas, fsession, subprog tailcalls, and timed may-goto.
- Integrates with extable handling through `EX_TYPE_BPF` and with runtime text patching for hotpatchable jumps/calls.

## Risks
- Instruction selection and branch-offset calculations are highly sensitive; multi-pass stabilization is necessary because short/long PC-relative encodings differ.
- Probe exception handling spans compiler, extable, and runtime register conventions; a mismatch would corrupt fault recovery.
- Trampoline generation must reconcile s390 ABI with BPF ABI, preserve register/stack contracts, and remain compatible with speculation thunks and ftrace patching.

## Test/Build Signals
- Build requirements are documented at the top: z196/z10/z9-109 instruction support and 64-bit mode.
- Runtime debug output is available through `bpf_jit_enable > 1`, including dumped generated code.
- The file advertises support through many `bpf_jit_supports_*()` predicates, which are consumed by generic BPF feature gating.
