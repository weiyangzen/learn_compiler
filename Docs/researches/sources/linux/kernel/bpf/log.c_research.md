# Research: sources/linux/kernel/bpf/log.c

## Purpose
This file implements BPF verifier logging and formatting helpers. It accepts user supplied verifier log buffers, writes verifier output either to the kernel log or to a user buffer, rotates truncated circular logs during finalization, and formats verifier state such as register types, scalar bounds, stack slots, dynptrs, iterators, and instruction state.

## Important APIs/Data Structures
Key exported APIs are `bpf_vlog_init()`, `bpf_verifier_vlog()`, `bpf_vlog_reset()`, `bpf_vlog_finalize()`, `bpf_verifier_log_write()`, `bpf_log()`, `verbose_linfo()`, `reg_type_str()`, `dynptr_type_str()`, `iter_type_str()`, `iter_state_str()`, `tnum_strn()`, `print_verifier_state()`, `bpf_vlog_alignment()`, and `print_insn_state()`. The central data object is `struct bpf_verifier_log`, especially `level`, `ubuf`, `len_total`, `start_pos`, `end_pos`, `len_max`, and temporary `kbuf`.

## Control Flow
Initialization stores requested log attributes and rejects inconsistent buffers, unsupported flags, zero log level with a buffer, or excessive size. Normal writes render one formatted message into the kernel buffer, then either print to `pr_err()` for `BPF_LOG_KERNEL`, append to a fixed user buffer for `BPF_LOG_FIXED`, or write into a circular user buffer. Reset can truncate back to an earlier log position and maintain a terminating NUL. Finalization rotates circular log contents in place with three reversals when truncation wrapped the buffer, reports actual size, and returns `-ENOSPC` if the final logical log exceeded the user buffer.

## Dependencies
The file depends on verifier structures from `<linux/bpf_verifier.h>`, BTF lookups for line info and type names, user access helpers, `tnum`, register state helpers, and kernel formatting utilities. It exports symbols consumed by verifier and other BPF subsystems.

## Integration Points
Verifier code calls `bpf_verifier_log_write()` and state printers to explain verification decisions to userspace. BTF line info is integrated through `bpf_find_linfo()` and `btf_name_by_offset()`. The helper `bpf_log()` is also available for non-verifier BPF kernel code that needs verifier-style logging.

## Risks
The highest risk is user-buffer handling: failed `copy_to_user()`, `copy_from_user()`, or `put_user()` disables `ubuf` and finalization returns `-EFAULT`. Circular-buffer arithmetic is sensitive to off-by-one behavior around terminating NULs and wrap boundaries. The formatter helpers rely on enum indexes and verifier invariants, so new register, stack, dynptr, or iterator states must update the string tables and switch statements.

## Test/Build Signals
Build coverage comes from `kernel/bpf/` verifier objects and BTF availability. Runtime signals include verifier selftests that inspect log text, log truncation behavior, line info output, register-state dumps, and syscall return codes `-EINVAL`, `-EFAULT`, and `-ENOSPC` for bad or undersized logs.
