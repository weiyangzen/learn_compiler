# Research: sources/linux/arch/x86/kernel/acpi/wakeup_64.S

## Purpose
This file implements the 64-bit ACPI suspend/resume assembly path, including the long-mode wakeup entry and the low-level suspend callout used by `sleep.c`.

## Important APIs/Data Structures
- Resume entry: `wakeup_long64`.
- Suspend entry: `do_suspend_lowlevel`.
- Saved state is split between scalar globals (`saved_rip`, `saved_rsp`, `saved_rbp`, `saved_rbx`, `saved_rdi`, `saved_rsi`, `saved_magic`) and the larger `saved_context` `pt_regs`/control-register structure.

## Control Flow
- `do_suspend_lowlevel` creates a frame, calls `save_processor_state`, stores general registers and flags into `saved_context`, records a resume RIP in `saved_rip`, snapshots key preserved registers, then calls `x86_acpi_enter_sleep_state(3)`.
- On failure or after wakeup, execution converges at `.Lresume_point`, which restores CR4/CR3/CR2/CR0, flags, stack pointer, preserved GPRs, optional KASAN stack state, and finally tail-jumps to `restore_processor_state`.
- `wakeup_long64` is the post-firmware entry in long mode: it checks `saved_magic`, reloads kernel data segments, restores the saved stack and key callee-saved registers, and jumps to the saved RIP continuation.
- A magic mismatch traps the CPU in an infinite loop after loading a recognizable marker into `%rcx`.

## Dependencies
- `sleep.c` seeds `initial_code = wakeup_long64` and the 64-bit magic value.
- The file uses architecture helpers such as `save_processor_state`, `restore_processor_state`, `pt_regs_*` offsets, and optional KASAN support.

## Integration Points
- The 64-bit S3 resume path returns into `sleep.c` only after this file has rebuilt minimal execution context.
- `saved_context` layout must stay synchronized with the offsets from `<asm/asm-offsets.h>`.

## Risks
- This path restores raw control-register state; stale or corrupted saved values are catastrophic.
- The assembly assumes exact coupling with the C-side magic constant, temporary stack handling, and saved register semantics.
- Optional KASAN stack unpoisoning means debug configurations exercise a slightly different resume path.

## Test/Build Signals
- `STACK_FRAME_NON_STANDARD do_suspend_lowlevel` signals nonstandard unwinding expectations.
- Compile-time behavior changes under `CONFIG_KASAN` and `CONFIG_KASAN_STACK`.
- Functional validation is real suspend/resume success; there is no dedicated selftest here.
