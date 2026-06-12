# Research: sources/linux/kernel/bpf/backtrack.c

## Purpose
`backtrack.c` implements BPF verifier scalar precision backtracking. It records jump history and walks verifier state ancestry backward to mark the registers and stack slots whose scalar values must be tracked precisely for safe pruning.

## Important APIs/Data Structures
- `bpf_push_jmp_history()` records branch/call/exit history in `struct bpf_verifier_state`.
- `struct backtrack_state` is used through verifier headers to hold per-frame register and stack bitmasks.
- Formatting helpers: `bpf_fmt_stack_mask()` and local `fmt_reg_mask()`.
- Backtracking helpers: `get_prev_insn_idx()`, `get_jmp_hist_entry()`, `backtrack_insn()`, `bt_*()` frame/mask helpers.
- Precision APIs: `bpf_mark_all_scalars_precise()` fallback and `bpf_mark_chain_precision()` targeted backtracking.

## Control Flow
During verification, control-flow events call `bpf_push_jmp_history()` to append or merge history entries. When the verifier needs a scalar precise, `bpf_mark_chain_precision()` initializes a backtrack mask for a register, walks instructions in reverse using straight-line indices plus recorded jump history, and calls `backtrack_insn()` to transfer precision requirements through ALU, load/store, atomic, jump, call, exit, and ld-imm instructions.

When the current state's dependencies are found, the algorithm marks parent states' scalar registers and spilled scalar stack slots as precise. Unsupported cases, such as indirect/absolute loads or hard-to-track pointer subtraction patterns, fall back to `bpf_mark_all_scalars_precise()`.

## Dependencies
- BPF verifier internals: `struct bpf_verifier_env`, `struct bpf_verifier_state`, function frames, register states, stack slots, jump history entries, and verifier logging.
- BPF instruction decoding macros and helper classifiers such as `bpf_pseudo_call()`, `bpf_calls_callback()`, and `bpf_is_sync_callback_calling_insn()`.
- Bitmap helpers for formatting masks.

## Integration Points
- Called from verifier state pruning and precision propagation logic.
- Writes verifier logs through `bpf_verifier_log_write()` and `bpf_verbose_insn()`.
- Coordinates with linked-register tracking via `bpf_bt_sync_linked_regs()` and mask helpers declared elsewhere.

## Risks
- The algorithm is correctness-critical: under-marking precision can allow unsafe verifier pruning, while over-marking hurts verifier performance.
- Subprogram and callback frame transitions are subtle and rely on exact `idx`/`subseq_idx` interpretation.
- Jump history allocation grows dynamically and must stay consistent with verifier state copies.
- The inspected snapshot shows a duplicated opening brace in `backtrack_insn()` and a duplicated scalar check line in `bpf_mark_all_scalars_precise()`, which are compile/maintenance risks.

## Test/Build Signals
- Build with `CONFIG_BPF_SYSCALL=y` and verifier enabled.
- Verifier selftests should include scalar precision through ALU chains, stack spills/fills, subprogram calls, callbacks, atomics, tail calls, unsupported fallback cases, and state pruning comparisons.
- `BPF_LOG_LEVEL2` output is a useful diagnostic signal for expected backtracking masks.
