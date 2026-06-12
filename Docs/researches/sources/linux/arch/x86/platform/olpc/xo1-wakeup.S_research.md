# Research: sources/linux/arch/x86/platform/olpc/xo1-wakeup.S

## Purpose
This assembly file implements the XO-1 low-level suspend/resume trampoline used to enter OFW-assisted sleep and restore processor context on wake.

## Important APIs/Data Structures
- `do_olpc_suspend_lowlevel` is the exported low-level suspend routine called from C.
- `save_registers` and `restore_registers` preserve GDT/IDT/LDT, control registers, general-purpose registers, flags, and stack pointer.
- `wakeup_start` is the resume landing point expected after OFW sleep returns.
- Static data slots record saved descriptors, CR0/CR4, and general-purpose state.

## Control Flow
- The entry path calls `save_processor_state`, saves extra register state, remembers the suspend stack pointer, and invokes `xo1_do_sleep`.
- Wake resumes at `wakeup_start`, which reinstalls page tables and control registers, reloads segment state and descriptor tables, flushes caches/TLB state, and jumps back to a saved return point.
- Final restoration resets the original stack pointer, emits POST/debug writes, restores saved registers, and calls `restore_processor_state`.

## Dependencies
- Depends on the paired C routines `save_processor_state`, `restore_processor_state`, and `xo1_do_sleep`.
- Uses x86 paging constants and kernel segment selectors.

## Integration Points
- This is the low-level bridge between the XO-1 PM C code and firmware-assisted sleep/resume mechanics.

## Risks
- The file manipulates CR0/CR3/CR4, descriptor tables, and stack state directly; any mismatch with C-side saved context is catastrophic.
- Firmware is assumed to return in a compatible protected-mode environment as documented in comments.

## Test/Build Signals
- Built with `CONFIG_OLPC_XO1_PM`.
- Its correctness is primarily inferred from successful suspend/resume on XO-1 hardware.
