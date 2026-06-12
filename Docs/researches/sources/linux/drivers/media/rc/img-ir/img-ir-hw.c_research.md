# Research: sources/linux/drivers/media/rc/img-ir/img-ir-hw.c

## Purpose
This file implements the ImgTec PDC infrared hardware decoder integration with rc-core in scancode mode. It converts per-protocol timing descriptions into hardware register values, registers an `rc_dev`, handles decoded-data interrupts, manages protocol switching, wake filters, repeat windows, clock-rate changes, and hardware quirks.

## Important APIs/Data Structures
Important entry points are `img_ir_probe_hw()`, `img_ir_remove_hw()`, `img_ir_setup_hw()`, `img_ir_isr_hw()`, `img_ir_suspend()`, and `img_ir_resume()`. Core internal structures are `img_ir_decoder`, `img_ir_reg_timings`, `img_ir_filter`, and `img_ir_priv_hw`. The decoder table is conditionally populated from `img_ir_nec`, `img_ir_jvc`, `img_ir_sony`, `img_ir_sharp`, `img_ir_sanyo`, `img_ir_rc5`, and `img_ir_rc6`. rc-core callbacks include `change_protocol`, `s_filter`, and `s_wakeup_filter`.

## Control Flow
Probe preprocesses decoder timing tables, records code-type quirks, installs timers/notifiers, allocates an `RC_DRIVER_SCANCODE` device, and registers it. Protocol changes select the first compatible decoder, stop timers, disable decoding, clear pending state, reset filters, convert timings for the current clock, write timing registers, and enable the control register. Interrupt handling reads status/data registers, applies length quirks, calls the active decoder's `scancode()` callback, then emits `rc_keydown()` or `rc_repeat()`. Repeat-capable protocols temporarily switch to repeat timings until `end_timer` restores normal timings.

## Dependencies
It depends on `img-ir.h` register accessors, protocol definitions in sibling `img-ir-*.c` files, Linux timers, spinlocks, common-clock notifiers, and rc-core scancode/filter APIs.

## Integration Points
The file is called by the parent ImgTec IR driver for setup, interrupt dispatch, and PM. It publishes protocol capabilities through rc-core and maps rc-core scancode filters into raw hardware match registers.

## Risks
The high-risk areas are lock/timer ordering during protocol changes, interrupt storms from biphase decode quirks, clock changes while a decoder is active, and filter min/max length tightening. Wake mode reuses normal timing data but swaps IRQ masks and filters, so stale filter state could cause missed wake events.

## Test/Build Signals
Build coverage depends on `CONFIG_IR_IMG_HW` and enabled protocol options. Runtime signals include rc-core device registration, sysfs protocol switching, filter programming, wake suspend/resume, repeat behavior, and debug logs showing converted timing register values and decoded scancodes.
