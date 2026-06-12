# Research: sources/linux/arch/xtensa/kernel/stacktrace.c

**Purpose**
Implements kernel and userspace backtracing for Xtensa, including windowed-register unwinding and generic stacktrace helpers used by perf/debug code.

**Important APIs/Data Structures**
- `xtensa_backtrace_user()` and `xtensa_backtrace_kernel()` callbacks over `struct stackframe`.
- `walk_stackframe()` as the common kernel unwinder.
- `save_stack_trace_tsk()`, `save_stack_trace()`, and `return_address()` exports.

**Control Flow**
User unwinding first walks live register windows, then follows spilled stack frames with guarded user memory reads. Kernel unwinding spills windows to the stack, walks frames until it reaches a user transition marker or stack bounds, and optionally hands off to the user unwinder. Generic stacktrace helpers collect PCs or stop at the requested skip depth.

**Dependencies**
- Linux stacktrace/export infrastructure and optional perf support.
- Xtensa frame macros, exception-return symbol knowledge, and uaccess helpers.

**Integration Points**
- Called by trap dumping code in `kernel/traps.c` and by generic stacktrace/perf subsystems.
- Uses `common_exception_return` to bridge kernel-to-user unwinding.

**Risks**
- Incorrect frame interpretation around windowed ABI transitions can silently produce misleading traces.
- User unwinding stops on access errors or bad PCs, so traces can truncate without strong diagnostics.
- Assumes stack bounds and exception-return conventions established by low-level entry code.

**Test/Build Signals**
- Build signal: perf-specific user/kernel backtrace exports depend on `CONFIG_PERF_EVENTS`; generic stacktrace helpers depend on `CONFIG_STACKTRACE`.
- Runtime signal: exported helpers surface in crash dumps, perf callchains, and `return_address()` users rather than dedicated tests.
