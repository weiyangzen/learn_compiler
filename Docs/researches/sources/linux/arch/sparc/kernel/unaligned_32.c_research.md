# Research: sources/linux/arch/sparc/kernel/unaligned_32.c

## Purpose
This is the SPARC32 C-side unaligned access handler. It decodes the faulting instruction, computes the effective address, emulates supported integer accesses for kernel mode, and signals user-space faults.

## Important APIs/Data Structures
- `enum direction` categorizes load/store/atomic/FP cases.
- Decode helpers: `decode_direction()`, `decode_access_size()`, `decode_signedness()`, and effective-address helpers.
- Entry points: `kernel_unaligned_trap()` and `user_unaligned_trap()`.
- External helpers: `do_int_load()` and `__do_int_store()` from `una_asm_32.S`.

## Control Flow
- Instruction bits determine direction, size, and signedness.
- Effective address calculation may flush register windows if register operands reside in user windows.
- Kernel-mode handling only supports integer loads/stores. Unsupported FP or atomic forms panic.
- Successful emulation advances `pc/npc`; failures fall back to `kernel_mna_trap_fault()`, which applies exception-table fixups or reports an oops.
- User-mode handling does not emulate here; it computes a safe fault address and sends `SIGBUS/BUS_ADRALN`.

## Dependencies
- Depends on SPARC register-window layout, exception tables, perf software events, and `die_if_kernel()`.
- Uses architecture-specific thread register conventions through `pt_regs` and `reg_window32`.

## Integration Points
- Reached from misalignment trap vectors in the trap table.
- Uses assembly byte-move helpers from `una_asm_32.S`.
- Fault recovery interacts with the kernel's `__ex_table` and user-signal machinery.

## Risks
- Effective-address decoding must match the hardware instruction format exactly.
- The handler intentionally refuses FP/atomic forms in kernel mode, so callers relying on broader emulation would fail hard.
- Window-flush logic is performance-sensitive and easy to get wrong for registers in spilled windows.

## Test/Build Signals
- Emits `PERF_COUNT_SW_ALIGNMENT_FAULTS` for successful kernel emulation attempts.
- Compile-time coupling to SPARC32 register-window structs is a strong signal of ABI sensitivity.

