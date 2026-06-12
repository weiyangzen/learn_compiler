# Research: sources/linux/arch/loongarch/power/suspend_asm.S

## Purpose
This assembly file provides the low-level LoongArch suspend entry/wakeup path used for Loongson S3-style sleep. It saves core registers, flushes caches, jumps to firmware/BIOS sleep code, and reconstructs enough execution context to re-enter the kernel after wakeup.

## Important APIs/data structures
- `loongarch_suspend_enter`.
- Macros `SETUP_SLEEP` and `SETUP_WAKEUP`.
- Global data references `acpi_saved_sp` and `loongarch_suspend_addr`.

## Control flow
- `SETUP_SLEEP` allocates a `pt_regs`-sized frame and stores the key general-purpose registers needed across sleep.
- `loongarch_suspend_enter` saves the current stack pointer to `acpi_saved_sp`, flushes all caches via `__flush_cache_all`, passes the wakeup label and saved stack pointer to the firmware suspend routine at `loongarch_suspend_addr`, and jumps there.
- On wake, execution resumes at `loongarch_wakeup_start`, which reinstalls DMW windows, jumps back into virtual addressing, enables paging in `CRMD`, restores the saved stack pointer, reloads saved registers with `SETUP_WAKEUP`, and returns.

## Dependencies
- LoongArch assembly support macros, address-space helpers, and stack-frame offsets.
- C-side suspend state in `suspend.c`.
- Cache flush routine from `mm/cache.c`.

## Integration points
- Called by `loongarch_acpi_suspend()` in `suspend.c`.
- Bridges between the Linux kernel’s virtual execution context and firmware-managed suspend/resume control flow.

## Risks
- Early wakeup code has to rebuild just enough MM state before normal C code runs; any ordering issue can fault before recovery is possible.
- The firmware ABI is implicit: it expects a wakeup address and stack pointer in the registers used here.

## Test/build signals
- Runtime signal: successful firmware entry and correct return to the kernel after wake.
- Structural signal: explicit cache flush and paging re-enable steps indicate sensitivity to resume ordering.
