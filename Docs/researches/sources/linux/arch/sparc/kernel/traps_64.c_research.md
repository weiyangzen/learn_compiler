# Research: sources/linux/arch/sparc/kernel/traps_64.c

## Purpose
This is the central SPARC64 trap-handling implementation. It turns low-level trap-table entries into Linux-visible faults, signals, oopses, cache/ECC recovery, sun4v hypervisor error handling, watchpoint handling, and trap-block initialization.

## Important APIs/Data Structures
- `struct tl1_traplog`: post-trap stack log emitted for traps taken above TL0.
- `struct cheetah_err_info` and `struct sun4v_error_entry`: machine-specific error snapshots for Cheetah-class CPUs and sun4v hypervisor reports.
- Exported interfaces include `die_if_kernel()`, `trap_block`, `register_dimm_printer()`, and `unregister_dimm_printer()`.
- Major handlers include `spitfire_*_access_exception()`, `sun4v_*_access_exception()`, `mem_address_unaligned()`, `sun4v_mem_corrupt_detect_precise()`, `do_illegal_instruction()`, `do_fpieee()`, `do_fpother()`, `do_div0()`, and `trap_init()`.

## Control Flow
- Trap-table assembly enters here with prepared `pt_regs`.
- Access exceptions first call `notify_die()`, then distinguish kernel/user mode.
- Kernel faults try exception-table fixups via `search_exception_tables()` before escalating to `die_if_kernel()`.
- User faults normalize 32-bit PCs when needed and send architecture-appropriate signals such as `SIGSEGV`, `SIGBUS`, `SIGILL`, or `SIGFPE`.
- Illegal-instruction handling decodes special cases: POPC emulation, LDQ/STQ emulation, VIS emulation, or math emulation fallback on sun4v/Niagara-style CPUs.
- Cheetah and sun4v error paths log, attempt limited recovery, re-enable hardware error reporting, and panic on non-recoverable conditions.
- `trap_init()` performs offset sanity checks used by assembly and seeds per-CPU trap metadata.

## Dependencies
- Consumes generic kernel services: extable fixups, signal delivery, notifier chains, context tracking, FPU state, reboot/panic paths, and kallsyms-backed stack printing.
- Relies on SPARC-specific helpers from `entry.h`, `kernel.h`, `kstack.h`, MMU/cache headers, and external emulation helpers such as `handle_popc()`, `handle_ldf_stq()`, `handle_ld_nf()`, `vis_emul()`, and `do_mathemu()`.
- Closely tied to trap-table assembly and per-CPU trap blocks defined elsewhere.

## Integration Points
- `ttable_64.S`, `tsb.S`, `winfixup.S`, and `urtt_fill.S` dispatch directly into these handlers.
- `unaligned_64.c` and `visemul.c` provide emulation used from illegal-instruction and misalignment paths.
- Hypervisor error queues feed `sun4v_resum_error()` and `sun4v_nonresum_error()`.
- Exposed DIMM-printer hooks let platform memory-controller code append physical-memory diagnostics.

## Risks
- Handler behavior depends on correct trap-frame layout and hard-coded offset checks; drift between C and assembly would be catastrophic.
- Some paths intentionally continue after partial hardware recovery, so subtle logging/recovery bugs can convert recoverable events into repeated machine checks.
- User/kernel distinction and 32-bit PC truncation are security-sensitive.
- `die_if_kernel()` assumes stack-chain validity heuristics; corrupted frames can degrade diagnostics.

## Test/Build Signals
- Built only for SPARC64 trap code and references many `CONFIG_*` branches such as `CONFIG_PCI`, `CONFIG_FUNCTION_GRAPH_TRACER`, and sun4v-specific logic.
- `trap_init()` uses `BUILD_BUG_ON()` to detect ABI drift with assembly offsets at compile time.
- Exported symbols and direct assembly entrypoints are strong signals that link-time breakage shows up quickly if signatures change.

