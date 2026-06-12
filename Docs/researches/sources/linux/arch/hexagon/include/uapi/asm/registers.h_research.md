# Research: sources/linux/arch/hexagon/include/uapi/asm/registers.h

## Purpose
This UAPI header defines the Hexagon saved-register ABI that the kernel and user-visible debugging or signal interfaces share. Its main job is to pin down the memory layout of `struct pt_regs` and `struct hvm_event_record` so low-level entry code, ptrace, signal restore, and core-dump code all agree on register offsets.

## Important APIs/Data Structures
`struct hvm_event_record` carries the event-linkage fields `vmel`, `vmest`, `vmpsp`, and `vmbadva`. `struct pt_regs` stores restart state, syscall number, packed predicate/user fields, loop and modifier registers, the general-purpose register bank, and the embedded event record; helper macros such as `pt_elr`, `pt_cause`, `pt_psp`, `pt_badva`, `user_mode`, `ints_enabled`, `pt_set_singlestep`, and `pt_set_kmode` provide canonical access.

## Control Flow
There is no executable control flow here, but the layout directly drives control flow in trap entry and return paths because assembly saves into this exact structure and higher-level code reads it back. The comment explicitly warns that reordering the register block would break consumers that assume the current in-memory ordering.

## Dependencies
The file is self-contained for C consumers and guarded from assembly inclusion with `#ifndef __ASSEMBLY__`. Its bitfield-style helper macros depend on Hexagon VM event-status encodings such as `HVM_VMEST_CAUSE_MSK` and `HVM_VMEST_UM_SFT`, which come from architecture headers included by downstream users rather than this file itself.

## Integration Points
The warning comments name `kernel/ptrace.c` and `kernel/signal.c` as hard layout consumers, and `kernel/asm-offsets.c` derives exported offsets from this structure for assembly code. Trap and VM event handlers in `kernel/traps.c`, `kernel/vm_events.c`, and `kernel/vm_entry.S` also rely on these fields when decoding causes, syscall state, and return context.

## Risks
This is ABI-sensitive: field reordering, width changes, or helper-macro semantic drift would break ptrace, signal restore, KGDB register mapping, or assembly save/restore code in hard-to-diagnose ways. The multiple overlaying unions also make padding assumptions significant across compiler and architecture changes.

## Test/Build Signals
The strongest build signal is `kernel/asm-offsets.c`, which emits offsets from `struct pt_regs`; any incompatible layout change will usually surface quickly in assembly consumers. Runtime signals would show up as broken signal delivery, incorrect stack traces, ptrace register corruption, or syscall restart failures.
