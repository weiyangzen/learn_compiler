# Research: sources/linux/drivers/media/pci/cx18/cx18-io.c

## Purpose
This file implements non-inline MMIO support routines for aligned memory fill, software interrupt mask management, CPU-side ack interrupt disabling, and encoder memory page selection.

## Important APIs/Data Structures
Public functions are `cx18_memset_io()`, `cx18_sw1_irq_enable()`, `cx18_sw1_irq_disable()`, `cx18_sw2_irq_enable()`, `cx18_sw2_irq_disable()`, `cx18_sw2_irq_disable_cpu()`, and `cx18_setup_page()`. They operate on `struct cx18` MMIO pointers and cached interrupt masks.

## Control Flow
`cx18_memset_io()` writes byte/word/dword chunks while aligning to CX23418 addresses. SW1/SW2 enable functions clear stale status, update cached masks from PCI enable registers, and write the new mask. Disable functions clear bits in cached masks. CPU ack disable clears selected bits in `SW2_INT_ENABLE_CPU`. Page setup reads register `0xD000F8`, updates page bits derived from the target address, and writes it back.

## Dependencies
It depends on `cx18-driver.h`, `cx18-io.h`, and interrupt register constants from `cx18-irq.h`.

## Integration Points
Firmware loading uses `cx18_setup_page()` for paged CPU/APU memory writes. Firmware init enables mailbox IRQs. Remove disables IRQ sources before cancelling work. Memory/queue code can use `cx18_memset_io()` for device memory clearing.

## Risks
Interrupt mask cache must remain synchronized with hardware registers or IRQs may be lost or continue after teardown. Page selection is global to the memory window, so callers must restore expected pages when done. Alignment logic must preserve exact byte counts.

## Test/Build Signals
Build verifies register constants and inline helpers. Runtime signals include mailbox interrupts arriving after enable, no new incoming work after disable during removal, successful firmware loads across page boundaries, and no MMIO verification failures.
