# Research: sources/linux/arch/s390/net/bpf_timed_may_goto.S

## Purpose
Provides the s390 assembly wrapper for `arch_bpf_timed_may_goto`, implementing the special ABI needed by timed-may-goto BPF support while preserving required registers and speculation-safe return behavior.

## Important APIs/Data Structures
- Exported symbol `arch_bpf_timed_may_goto`.
- Stack-frame layout macros (`R2_OFF`, `RETADDR_OFF`, `FRAME_SIZE`, `FRAME_OFF`) validated against `__SF_BACKCHAIN`.
- `GEN_BR_THUNK %r1` and `BR_EX %r1` integrate speculation-safe branch behavior.
- Calls into the C helper `bpf_check_timed_may_goto`.

## Control Flow
The function saves `%r2-%r5`, `%r14`, the return address in `%r0`, and `%r15`, builds a custom stack frame/backchain, computes the combined argument address from `%r12` and `%r13`, and calls `bpf_check_timed_may_goto`. It then moves the return value back into `%r12`, restores the saved registers and original stack pointer, reloads the saved return address into `%r1`, and returns through the branch-expoline helper.

## Dependencies
- s390 linkage/offset headers and no-spec branch macros.
- The BPF JIT backend, which declares timed-may-goto support and expects this helper to exist.

## Integration Points
- Built alongside `bpf_jit_comp.c` under `CONFIG_BPF_JIT`.
- Encodes the bridge between JIT-generated code conventions and the generic C timing check.

## Risks
- The function uses a nonstandard ABI, so any change in the calling convention on either side would break it.
- Stack-layout macros are intentionally compile-time checked; divergence from `__SF_BACKCHAIN` would corrupt unwinding or returns.

## Test/Build Signals
- The `#error Stack frame layout calculation is broken` check is the strongest build-time invariant.
- Successful assembly/link under `CONFIG_BPF_JIT` validates symbol and ABI availability, but runtime correctness depends on JIT-generated callers.
