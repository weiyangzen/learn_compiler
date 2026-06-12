# Research: sources/linux/arch/xtensa/kernel/traps.c

**Purpose**
Owns Xtensa exception/trap dispatch, default exception-to-signal translation, register/stack dumps, and fatal die handling.

**Important APIs/Data Structures**
- Compressed `dispatch_init_table[]` mapping exception causes to fast handlers or C handlers.
- `trap_init()`, `secondary_trap_init()`, and temporary `trap_set_handler()`.
- Per-cause handlers such as `do_interrupt()`, `do_illegal_instruction()`, `do_div0()`, `do_unaligned_user()`, `do_debug()`, and `do_unhandled()`.
- Diagnostics: `show_regs()`, `show_stack()`, `die()`.

**Control Flow**
Initialization seeds per-CPU fast-user, fast-kernel, and default-handler tables with generic handlers and then overlays cause-specific entries from `dispatch_init_table`. Runtime exceptions land in low-level vectors, which consult these tables and eventually reach C handlers here. User faults are translated to Linux signals, kernel faults escalate through `die()`, and interrupt handling loops through pending interrupt levels until no enabled sources remain.

**Dependencies**
- Linux task, signal, hardirq, kallsyms, ratelimit, and breakpoint infrastructure.
- Xtensa ptrace/processor/trap definitions, stack unwinder, and optional page-fault or coprocessor handlers.
- Per-CPU exception/debug tables consumed by vector code.

**Integration Points**
- Low-level assembly in `vectors.S` and entry code depends on the per-CPU `exc_table`/`debug_table` layouts.
- Invokes `do_page_fault()` from `mm/fault.c` and optional PMU/breakpoint helpers.
- Crash reporting uses stack walking from `kernel/stacktrace.c`.

**Risks**
- Dispatch table mistakes break whole exception classes for either user or kernel mode.
- Division-by-zero detection depends on recognizing the `DIV0` marker left by software divide helpers, coupling trap behavior to assembly helper encodings.
- Fatal paths run with limited state; lock ordering or recursion bugs in diagnostics can turn recoverable reports into hard hangs.

**Test/Build Signals**
- Build signal: behavior changes with many config knobs (`CONFIG_MMU`, `CONFIG_PFAULT`, `CONFIG_HAVE_HW_BREAKPOINT`, `XTENSA_FAKE_NMI`, `CONFIG_XTENSA_LOAD_STORE`).
- Runtime signal: ratelimited fault logs, explicit oops/panic output, and stack/register dumps are the primary observability.
