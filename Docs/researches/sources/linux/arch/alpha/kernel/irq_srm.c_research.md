# Research: sources/linux/arch/alpha/kernel/irq_srm.c

## Purpose
This file handles interrupts that are masked and acknowledged through the SRM console instead of a directly programmed chipset register block.

## Important APIs/Data Structures
- `srm_irq_lock`: spinlock serializing `PAL_cserve`-style SRM calls.
- `srm_enable_irq()` / `srm_disable_irq()`: `irq_chip` methods implemented via `cserve_ena()` and `cserve_dis()`.
- `srm_irq_type`: Linux `irq_chip` for SRM-managed lines.
- `init_srm_irqs()`: binds the chip to Linux IRQs in a configurable range.
- `srm_device_interrupt()`: resolves an SRM vector to a Linux IRQ and dispatches it.

## Control Flow
Initialization iterates IRQs 16 through `max - 1`, skips any masked in `ignore_mask` for vectors below 64, and installs `srm_irq_type` with `handle_level_irq` and `IRQ_LEVEL` status. Runtime enable/disable paths serialize calls into SRM so concurrent CPUs do not race PAL console state. When an interrupt arrives, `srm_device_interrupt()` decodes the Linux IRQ as `(vector - 0x800) >> 4` and passes it to `handle_irq()`.

## Dependencies
- `cserve_ena` and `cserve_dis` assembly wrappers from `head.S`.
- Generic IRQ core APIs and helpers from `<linux/irq.h>`.
- Shared Alpha declarations from `"irq_impl.h"` and `"proto.h"`.

## Integration Points
- Used by Alpha platforms where the SRM console retains interrupt-control responsibility.
- Supplies a device-interrupt front-end compatible with the generic `handle_irq()` path.
- Locks around SRM service calls acknowledge that PAL/SRM concurrency guarantees are uncertain.

## Risks
- The file assumes the SRM PALcode vector encoding and service semantics are stable.
- If SRM calls are actually SMP-safe, the lock is unnecessary overhead; if they are not, removing it would be unsafe.
- IRQ decoding from vectors is simple arithmetic with no validation, so malformed vectors could dispatch wrong IRQs.

## Test/Build Signals
- Build signals: depends on the `cserve_*` symbols from `head.S`.
- Runtime signals: interrupt delivery failures appear as SRM-managed device IRQ loss; no internal logging is present.
- No tests are provided; validation is by functional interrupt handling on SRM-controlled Alpha systems.
