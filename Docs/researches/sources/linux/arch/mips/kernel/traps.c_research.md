# Research: sources/linux/arch/mips/kernel/traps.c

## Purpose
Owns the MIPS exception and trap subsystem. It installs exception vectors, reports register/stack state, emulates selected instructions, dispatches trap handlers, handles FPU/MSA/watch/cache-parity/NMI cases, and coordinates board-specific trap hooks.

## Important APIs/Data Structures
- Board hook pointers: `board_be_init`, `board_nmi_handler_setup`, `board_ejtag_handler_setup`, `board_bind_eic_interrupt`, `board_ebase_setup`, `board_cache_error_setup`.
- Global vector state: `ebase`, `exception_handlers[32]`, `vi_handlers[64]`, `cp0_compare_irq`, `cp0_perfcount_irq`, `cp0_fdc_irq`, and `hwrena`.
- Diagnostic helpers: `show_stack()`, `show_regs()`, `die()`, `show_code()`.
- Instruction-emulation helpers: `simulate_llsc()`, `simulate_rdhwr*()`, `simulate_sync()`, `simulate_fp()`, and optional Loongson CPUCFG emulation.
- Vector installation helpers: `set_except_vector()`, `set_vi_handler()`, `set_handler()`, `set_uncached_handler()`, `per_cpu_trap_init()`, and `trap_init()`.

## Control Flow
- `trap_init()` allocates or selects `ebase`, lets board code adjust it, initializes per-CPU trap state for the boot CPU, installs default vectors, binds specialized handlers according to CPU features, flushes icache, sorts DBE exception tables, and registers coprocessor-2 callbacks.
- `per_cpu_trap_init()` configures status/HWRENA/exception-vector registers, derives compare/perf/FDC interrupt numbers, initializes ASID state, and sets up CPU cache/TLB handling for each CPU.
- Individual exception handlers such as `do_be()`, `do_ov()`, `do_fpe()`, `do_trap_or_bp()`, `do_ri()`, `do_cpu()`, `do_watch()`, `do_mcheck()`, `do_ftlb()`, and `do_gsexc()` enter exception context, optionally notify debuggers/kprobes, emulate or signal where possible, and panic/oops when recovery is unsafe.
- NMI and EJTAG handlers use separate flows that patch EPC/DEPC and invoke notifier chains or fatal reporting.

## Dependencies
- Depends on a large cross-section of MIPS architecture helpers: CP0 register access, branch emulation, FPU emulator, MSA/DSP helpers, TLB code generation, cache parity facilities, perf events, notifier chains, memblock, and CPU PM notifiers.
- Works closely with assembly exception-entry stubs declared as `extern` symbols.

## Integration Points
- Supplies the architecture exception backbone used by every other MIPS subsystem in the subset.
- Exposes hook points used by platform files such as `smp-bmips.c`.
- Shares state with `syscall.c` (`ll_bit`, `ll_task`), `stacktrace.c` (`raw_show_trace`), `time.c` (compare IRQ interpretation), and unaligned/signal behavior.
- Registers a CPU PM notifier to restore status/HWRENA/vector state across low-power transitions.

## Risks
- The file is feature-dense and CPU-variant-heavy; many branches only execute on specific ISA revisions or optional extensions.
- Exception emulation changes user-visible semantics directly, so regressions are subtle and architecture-specific.
- Vector installation manipulates raw exception memory and must keep alignment, mode bits, and cache flushes correct.
- Several fatal paths intentionally panic after limited diagnostics, which is correct for safety but reduces recovery margin.

## Test/Build Signals
- `trap_init()` and `arch_initcall(trap_pm_init)` are the primary integration hooks.
- Successful compilation depends on many feature macros and external assembly stubs being consistent.
- Runtime signals include working exception dispatch, vector installation, `rdhwr` behavior, debugger hooks, and board-specific trap overrides.
