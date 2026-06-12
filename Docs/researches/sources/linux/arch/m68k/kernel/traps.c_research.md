# Research: sources/linux/arch/m68k/kernel/traps.c

## Purpose
This file is the main m68k exception and fault handler implementation. It decodes bus/address/FPU/trap exceptions, routes recoverable faults into the MM subsystem, reports fatal kernel traps, and maps user exceptions to Linux signals.

## Important APIs/data structures
Important functions include CPU-specific fault helpers such as `access_error060()`, `access_error040()`, `bus_error030()`, and `access_errorcf()`, plus exported entry points `buserr_c()`, `trap_c()`, `show_registers()`, `show_stack()`, `die_if_kernel()`, `set_esp0()`, `fpsp040_die()`, and `fpemu_signal()`. Key data structures are `struct frame`, `struct pt_regs`, vector-name tables, and `space_names[]`.

## Control flow
`buserr_c()` selects a hardware-specific fault decoder based on CPU family and trap-frame format. Those decoders inspect MMU status words, perform writeback cleanup where required, invoke `do_page_fault()` for recoverable memory faults, and fall back to signal delivery or kernel death for unrecoverable cases. `trap_c()` handles non-bus exceptions: supervisor-mode traps attempt exception-table fixups, otherwise report fatal kernel errors; user-mode traps map vector numbers to Linux signals and fault addresses. Diagnostic helpers print stack/register state and traces.

## Dependencies
It depends on `do_page_fault()` from `../mm/fault.h`, exception tables, FPU support, TLB/cache helpers, platform MMU headers for Sun-3 and ColdFire, and generic signal/ptrace/debug infrastructure.

## Integration points
`vectors.c` installs the exception entry points that land here. `signal.c` shares frame-format logic via `fixup_exception()` and `berr_040cleanup()`. `process.c` and ptrace consume the same register layout. Board setup also influences behavior through CPU/MMU globals and platform MMU helpers.

## Risks
This file encodes the most hardware-specific correctness rules in the port. CPU-family divergence, writeback corner cases, and supervisor/user fault distinctions make it high risk. A mistake here can silently corrupt state, misdeliver signals, or panic the kernel on valid user faults.

## Test/build signals
Runtime signals include correct page-fault recovery, reliable signal mapping for user exceptions, and useful crash diagnostics. Build coverage is highly configuration-dependent across 020/030/040/060, ColdFire, Sun-3, FPU, and MMU options.
