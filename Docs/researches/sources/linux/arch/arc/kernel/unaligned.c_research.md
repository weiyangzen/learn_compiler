# Research: sources/linux/arch/arc/kernel/unaligned.c

## Purpose
Implements software emulation of user-mode misaligned loads and stores on ARC when `CONFIG_ARC_EMUL_UNALIGNED` is enabled.

## Important APIs/Data Structures
- `misaligned_fixup()` is the public entry point used by trap handling.
- `struct disasm_state` from `asm/disasm.h` carries decoded instruction fields such as width, writeback mode, operands, and destination register.
- Inline access macros (`get16/32_unaligned_check`, `put16/32_unaligned_check`) perform bytewise emulation with exception-table guarded fault handling.

## Control Flow
- The handler rejects kernel-mode faults or disabled emulation early.
- It optionally logs a one-time or per-instance warning, disassembles the faulting instruction, validates that it is an emulatable non-byte access, then dispatches to `fixup_load()` or `fixup_store()`.
- On success it advances `regs->ret`, including delay-slot and zero-overhead-loop adjustments, and reports a software alignment-fault perf event.
- Any decode or bytewise access failure sets `state.fault` and returns failure to the trap layer.

## Dependencies
- Depends on the ARC instruction decoder in `asm/disasm.h` plus register accessor helpers exposed with that decoder.
- Uses exception-table style inline asm for fault-tolerant user memory access.
- Integrates with perf through `perf_sw_event(PERF_COUNT_SW_ALIGNMENT_FAULTS, ...)`.

## Integration Points
- Called from `do_misaligned_access()` in `traps.c`.
- Sysctl-facing globals `unaligned_enabled` and `no_unaligned_warning` expose behavior tuning to system policy.

## Risks
- Decoder assumptions must stay synchronized with real ISA encodings and addressing modes.
- Only user-mode accesses are emulated; kernel misaligned faults still escalate.
- Delay-slot and loop-counter repair are subtle and easy to regress for corner-case control flow.

## Test/Build Signals
- Gated by `CONFIG_ARC_EMUL_UNALIGNED`; otherwise the stub in `unaligned.h` takes over.
- Runtime signal is successful continuation after user misaligned accesses plus optional kernel warning output.
- Fault-in-fixup diagnostics (`Alignment trap: fault in fix-up`) indicate either non-emulatable instructions or bad user addresses.
