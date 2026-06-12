# Research: sources/linux/arch/s390/kernel/stacktrace.c

## Purpose
- Implements kernel and user stack walking for s390, including reliable kernel unwinds and user-frame decoding that understands the s390 vDSO wrapper’s non-standard frame layout.

## Important APIs and Data Structures
- `arch_stack_walk()` and `arch_stack_walk_reliable()`: generic kernel stacktrace entry points used by tracing, diagnostics, and perf.
- `arch_stack_walk_user_common()`: shared user-stack traversal for plain stack traces and perf callchains.
- `struct unwind_state`: consumed through `unwind_for_each_frame()` and `unwind_get_return_address()`.
- `struct stack_frame_vdso_wrapper`: special vDSO wrapper layout handled explicitly during user unwinds.

## Control Flow
- Kernel walking repeatedly advances `unwind_state`, extracts a return address, and stops on end-of-stack or consumer rejection.
- Reliable walking rejects non-task stacks, frames containing `pt_regs`, missing return addresses, rethook trampolines, and any unwind error.
- User walking seeds the first IP from `pt_regs`, then follows backchains under `pagefault_disable()`, switching to the wrapper-specific return-address extraction path when the current IP lies inside the vDSO text.
- Basic sanity checks reject misaligned stack pointers, addresses below `mmap_min_addr`, and addresses beyond the task’s ASCE limit.

## Dependencies
- s390 unwind backend (`asm/unwind.h`), ptrace register helpers, perf callchain storage, current MM context, and vDSO placement helpers.
- User-stack memory access helpers and the ABI-specific frame layout from s390 entry/vDSO code.

## Integration Points
- Used by perf, generic stacktrace facilities, diagnostics, and any code requesting kernel or user backtraces.
- The user unwinder depends on `vdso_text_size()` and `current->mm->context.vdso_base` provided by `vdso.c`.

## Risks
- User unwinds are inherently best-effort; stale or corrupted user frames can truncate traces or yield misleading addresses.
- Reliable kernel walking is intentionally strict, so instrumentation features like rethook make traces unusable for “reliable” consumers.
- The vDSO wrapper exception path must stay synchronized with assembly wrapper layout changes.

## Test/Build Signals
- Functional signals include correct perf callchains, expected stack dumps in kernel diagnostics, and accurate unwinds through vDSO-mediated syscalls/signals.
- Regressions typically surface as missing frames, rejected reliable unwinds, or bogus user-space return addresses.
