# Research: sources/linux/arch/arm/common/krait-l2-accessors.c

## Purpose
This file implements synchronized indirect register access helpers for Qualcomm Krait L2 cache controller registers. It hides the required CP15 programming sequence behind simple set/get functions.

## Important APIs/Data Structures
The two exported APIs are `krait_set_l2_indirect_reg(u32 addr, u32 val)` and `krait_get_l2_indirect_reg(u32 addr)`. A `DEFINE_RAW_SPINLOCK(krait_l2_lock)` serializes access to the indirect register window.

## Control Flow
Both helpers acquire the raw spinlock with IRQ state saved, program the target L2 window selector via `mcr` to `l2cpselr`, execute an `isb()`, then either write or read the window data register `l2cpdr`, and finally release the lock. The write helper performs an additional `isb()` after writing.

## Dependencies
It depends on ARM-specific inline assembly support, barrier primitives from `asm/barrier.h`, and the Krait L2 accessor declarations in `asm/krait-l2-accessors.h`. The code also assumes the CPU actually implements the relevant CP15 interface.

## Integration Points
These helpers are used by Krait-specific low-level code that needs to manipulate L2 controller state without open-coding the CP15 access sequence. The exported symbols make the functions available outside this compilation unit.

## Risks
This code is hardware-specific and has no feature probing internally, so calling it on the wrong CPU class would be unsafe. Because the interface exposes raw register addresses, misuse by callers can still corrupt cache-controller state even though the access sequencing is serialized correctly.

## Test/Build Signals
Build validation is straightforward when `CONFIG_KRAIT_L2_ACCESSORS` is enabled. Runtime confidence requires execution on Krait hardware and exercising known-safe indirect register reads and writes.
