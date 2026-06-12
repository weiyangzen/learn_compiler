# Research: sources/linux/arch/arc/net/bpf_jit_core.c

## Purpose
This file is the ARC architecture's back-end-agnostic control layer for eBPF JIT compilation. It does not encode ARC instructions directly; instead it drives a lower-level ARC JIT back end from `bpf_jit.h`, manages pass structure, buffer sizing, relocation-sensitive recompilation, and final publication of the generated function.

## Important APIs/data structures
- `struct jit_buffer` tracks the output buffer pointer, total estimated length, and current emit index.
- `struct arc_jit_data` preserves `bpf_binary_header` and the `bpf2insn` offset map across an extra relocation-fixup pass.
- `struct jit_context` is the central state carrier: program pointer, emit/dry-run mode, zero-extension policy, offset map, frame size, epilogue offset, extra-pass flags, and success state.
- Top-level APIs are `bpf_int_jit_compile()`, `do_normal_pass()`, and `do_extra_pass()`.
- Core pipeline helpers are `jit_prepare()`, `jit_compile()`, `jit_finalize()`, `jit_resume_context()`, and `jit_patch_relocations()`.
- Translation helpers include `handle_prologue()`, `handle_epilogue()`, `handle_body()`, `handle_insn()`, `handle_jumps()`, `handle_call()`, and `handle_ld_imm64()`.

## Control flow
- `bpf_int_jit_compile()` dispatches either a first normal pass or a relocation patch pass based on `prog->jited`.
- The normal path initializes context, performs a dry run in `jit_prepare()` to compute per-BPF offsets and total length, allocates executable storage, then emits real code in `jit_compile()`.
- `handle_body()` iterates over BPF instructions, records BPF-to-JIT offsets during the dry run, and lets `handle_insn()` translate each opcode family.
- Jump handling converts BPF conditions into ARC-private condition codes, optionally materializes immediate operands into a temporary register, validates target indices, and asks the back end whether the jump displacement is encodable.
- `handle_call()` and `handle_ld_imm64()` are the two relocation-sensitive cases. If final addresses are not yet known, they request `need_extra_pass`.
- `jit_finalize()` either publishes the code immediately by locking the memory read/execute and filling JIT line info, or stores enough state in `prog->aux->jit_data` for a later relocation patch pass.
- The extra pass resumes saved state and only retranslates relocation-bearing instructions at previously computed offsets.

## Dependencies
- Depends on kernel BPF core types and helpers such as `struct bpf_prog`, `struct bpf_verifier_env`, `bpf_jit_get_func_addr()`, `bpf_jit_binary_alloc()`, `bpf_jit_binary_lock_ro()`, and `bpf_prog_fill_jited_linfo()`.
- Relies heavily on ARC-specific emit/check helpers from `bpf_jit.h`, such as `arc_prologue()`, `gen_jmp_32()`, `gen_func_call()`, `mov_r64_i64()`, and register-usage helpers.
- Uses kernel memory allocation, cache flush, and logging primitives.

## Integration points
- Publishes the final entry point through `prog->bpf_func`, `prog->jited_len`, and `prog->jited`.
- Exchanges relocation-pass state through `prog->aux->jit_data`.
- Interfaces with the ARC-specific emitter back end but intentionally keeps most policy, pass ordering, and error handling in this file.
- Uses verifier metadata like `verifier_zext`, `stack_depth`, and pseudo-call/immediate conventions to drive code generation policy.

## Risks
- The design assumes dry-run and emit passes stay byte-for-byte consistent; divergence is treated as a hard fault.
- Jump feasibility depends on accurate `bpf2insn` mappings and back-end range checks; any mismatch corrupts control flow.
- Extra-pass correctness depends on `jit_data` survival and the assumption that relocation-bearing instructions do not change size when patched.
- Unsupported opcodes fail with `-EOPNOTSUPP`, so back-end/front-end drift could silently reduce JIT coverage.

## Test/build signals
- Build signal is simple inclusion in the ARC BPF JIT build via `bpf_jit.h` and the architecture BPF configuration path.
- Runtime success is signaled by `prog->jited=1`, populated `bpf_func`, and optional debug dumps through `bpf_jit_dump()` or `dump_bytes()`.
- Error paths emit targeted `pr_err()` messages for size mismatches, invalid jump targets, allocation failures, and relocation issues, which are the main observability hooks when validating the JIT.
