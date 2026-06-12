# Research: sources/linux/arch/x86/kernel/kprobes/ftrace.c

## Purpose
This file implements the x86 fast path for kprobes-on-ftrace. Instead of trapping on an `int3`, it reuses ftrace callbacks at instrumented function entry points and adapts the callback context to look like a kprobe hit.

## Important APIs/data structures
- `kprobe_ftrace_handler()`: ftrace callback that dispatches a kprobe hit.
- `arch_prepare_kprobe_ftrace()`: marks a kprobe as ftrace-backed by clearing copied-instruction state and disabling boostability.
- Uses `ftrace_test_recursion_trylock()` / `ftrace_test_recursion_unlock()` to avoid recursion.
- Uses normal kprobe per-CPU state via `current_kprobe` and `kprobe_ctlblk`.

## Control flow
When ftrace invokes `kprobe_ftrace_handler()`, the handler first checks global disable state and recursion locking. It looks up a kprobe at the callback IP, skips disabled probes, and either increments missed counts if another probe is already active or builds the expected state for a normal kprobe pre-handler invocation. Because kprobe handlers expect a breakpoint-style `%ip`, it temporarily sets `regs->ip` to `ip + 1`, runs the pre-handler, optionally emulates single-step completion for post-handlers by advancing to `ip + MCOUNT_INSN_SIZE`, then restores the original `%ip`.

## Dependencies
- ftrace callback interfaces and recursion helpers.
- Generic kprobes state helpers such as `get_kprobe()`, `kprobe_running()`, `get_kprobe_ctlblk()`, and missed-count tracking.
- x86 text size constants like `INT3_INSN_SIZE` and `MCOUNT_INSN_SIZE`.

## Integration points
- Used only when `CONFIG_KPROBES_ON_FTRACE` is enabled and the probe site is suitable for ftrace attachment.
- Reuses ordinary kprobe pre/post handlers and status state, avoiding separate handler semantics.

## Risks
- The handler relies on carefully faking `%ip` transitions to match breakpoint semantics; mismatches would break existing kprobe handlers.
- Because this path bypasses copied-instruction execution, it is limited to probes compatible with function-entry ftrace instrumentation.
- Recursion handling is essential; missing locks would reenter via tracing infrastructure.

## Test/build signals
- Build presence is controlled by `CONFIG_KPROBES_ON_FTRACE`.
- Runtime validation includes probes firing through ftrace without breakpoint traps and correct post-handler behavior.
- Missed-count increments on nested execution are a useful correctness signal.
