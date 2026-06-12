# Research: sources/linux/arch/parisc/kernel/kgdb.c

## Purpose
`kgdb.c` provides the PA-RISC architecture backend for KGDB: die-notifier integration, register conversion to and from the GDB wire format, breakpoint insertion/removal, and single-step/continue exception handling.

## Important APIs/data structures
- `arch_kgdb_ops`: advertises the compiled breakpoint instruction bytes.
- `kgdb_notifier`: die notifier that routes traps into KGDB.
- Initialization hooks:
  - `kgdb_arch_init()`
  - `kgdb_arch_exit()`
- Register marshaling:
  - `pt_regs_to_gdb_regs()`
  - `gdb_regs_to_pt_regs()`
  - `sleeping_thread_to_gdb_regs()`
- Breakpoint/flow control:
  - `kgdb_arch_set_pc()`
  - `kgdb_arch_set_breakpoint()`
  - `kgdb_arch_remove_breakpoint()`
  - `kgdb_arch_handle_exception()`

## Control flow
- Trap integration:
  - `kgdb_arch_init()` registers `kgdb_notifier`.
  - `kgdb_notify()` saves/restores local IRQ state around `__kgdb_notify()`.
  - `__kgdb_notify()` passes the exception to `kgdb_handle_exception()` and returns `NOTIFY_STOP` if KGDB consumes it.
- Register conversion copies general, floating-point, space, and queue/control registers between `struct pt_regs` and `struct parisc_gdb_regs`.
- Sleeping-thread conversion temporarily substitutes kernel stack/program-counter fields (`ksp`, `kpc`) before serializing.
- Breakpoints are planted by saving the original instruction with `copy_from_kernel_nofault()` and patching live text with `__patch_text()`.
- Exception command handling:
  - `c`, `D`, `k` clear single-step state and optionally move PC
  - `s` enables single-step, optionally moves PC, and programs control register 0 / PSW_R to step the instruction queue correctly
  - if continuing from a compiled breakpoint trap, `step_instruction_queue()` advances `iaoq[]` past the break instruction

## Dependencies
- Generic KGDB and die-notifier infrastructure.
- PA-RISC trap and register definitions from `asm/ptrace.h`, `asm/traps.h`, `asm/processor.h`.
- Live text patching and cache consistency helpers.

## Integration points
- Any PA-RISC trap that enters the die-notifier chain can be intercepted by KGDB through this backend.
- Breakpoint patching interacts with the same text-modification machinery used by ftrace, alternatives, and kprobes.

## Risks
- Register layout must match GDB’s expected PA-RISC register order exactly; mismatches would make remote debugging misleading or unsafe.
- Live breakpoint patching in kernel text is inherently risky if cache/TLB/text synchronization changes.
- The stepping logic is sensitive to PA-RISC’s two-entry instruction queue and compiled breakpoint trap semantics.

## Test/build signals
- Feature is meaningful only with KGDB enabled and a remote debugger attached.
- Validation signals include correct register display, working software breakpoints, and reliable single-step/continue behavior.
- The file has little self-checking beyond error returns from `copy_from_kernel_nofault()`.
