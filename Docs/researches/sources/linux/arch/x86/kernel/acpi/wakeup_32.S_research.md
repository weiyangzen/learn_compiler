# Research: sources/linux/arch/x86/kernel/acpi/wakeup_32.S

## Purpose
This file provides the 32-bit low-level ACPI suspend and resume assembly path used around S3 entry and wakeup.

## Important APIs/Data Structures
- Resume entry: `wakeup_pmode_return`.
- Suspend entry: `do_suspend_lowlevel`.
- Internal helpers: `save_registers` and `restore_registers`.
- Shared state in `.data` includes `saved_magic`, `saved_eip`, `saved_idt`, `saved_ldt`, `saved_tss`, and saved general-register snapshots.

## Control Flow
- `do_suspend_lowlevel` saves processor state, snapshots register/descriptor state, calls `x86_acpi_enter_sleep_state(3)`, and if sleep entry fails jumps to the local resume label.
- `save_registers` records IDT/LDT/TSS, the caller-visible stack, preserved registers, flags, and the continuation EIP.
- `wakeup_pmode_return` runs after firmware wakeup: reload segment selectors, IDT/LDT, flush `CR3`, perform `wbinvd`, restore the saved stack, verify `saved_magic`, then jump back to the saved continuation address.
- `restore_registers` restores the preserved register subset and EFLAGS before returning into the C path.
- A `bogus_magic` label intentionally loops forever if resume metadata is inconsistent.

## Dependencies
- The file depends on `sleep.c` for `x86_acpi_enter_sleep_state()` and on architecture helpers `save_processor_state` and `restore_processor_state`.
- Shared globals such as `saved_magic` are coordinated through `sleep.h` and the wakeup header prepared in low memory.

## Integration Points
- `x86_acpi_suspend_lowlevel()` in `sleep.c` sets `header->pmode_entry` to `wakeup_pmode_return` and seeds `saved_magic`.
- Resume firmware transfers control back into this file before the kernel fully reconstructs its original execution context.

## Risks
- The path assumes descriptor tables and saved stack state are valid across the firmware round trip.
- A magic mismatch becomes an intentional hard hang, which is useful for fail-stop behavior but poor for recovery.
- The code flushes caches and reloads `CR3`; any mismatch in paging or descriptor setup is fatal.

## Test/Build Signals
- `SYM_CODE_START/END` and `.data` symbols define the ABI consumed by the C side.
- There are no in-file tests; resume success is the practical validation signal.
