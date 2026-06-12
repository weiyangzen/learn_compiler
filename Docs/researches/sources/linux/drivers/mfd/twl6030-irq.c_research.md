# Research: sources/linux/drivers/mfd/twl6030-irq.c

## Purpose
This file implements the TWL6030/TWL6032 power-interrupt-handler interrupt demultiplexer. The chip exposes three 8-bit interrupt status banks, and this driver maps those PIH bits onto nested Linux IRQs for the functional child modules of the TWL core.

## Important APIs/Data Structures
- `struct twl6030_irq` stores the parent IRQ, nested IRQ domain, wake bookkeeping, PM notifier, dummy-derived IRQ chip, and the SoC-specific bit-to-module mapping table.
- `twl6030_interrupt_mapping[]` and `twl6032_interrupt_mapping[]` translate PIH status bit positions to TWL module interrupt offsets.
- `twl6030_init_irq()` is the exported initialization entry used by the TWL core to allocate the IRQ domain, mask/clear chip status, and request the parent threaded IRQ.
- `twl6030_exit_irq()` unregisters the PM notifier and frees the parent IRQ.
- `twl6030_interrupt_mask()` and `twl6030_interrupt_unmask()` are exported helpers for masking or unmasking PIH bits.
- `twl6030_irq_domain_ops` maps firmware IRQ specifiers onto Linux virtual IRQs using `irq_domain_xlate_onetwocell`.

## Control Flow
Initialization matches the device against `ti,twl6030` or `ti,twl6032`, allocates global `twl6030_irq`, masks all PIH line/status bits, clears pending status, clones `dummy_irq_chip`, installs a wake callback, and creates a linear IRQ domain for `TWL6030_NR_IRQS`. It then requests the parent IRQ as a oneshot threaded handler.

When the parent IRQ fires, `twl6030_irq_thread()` burst-reads `REG_INT_STS_A` through `REG_INT_STS_C`, applies the VBUS workaround, scans set bits, finds the mapped nested virtual IRQ, and calls `handle_nested_irq()`. It clears all three status banks using a single write to `REG_INT_STS_A`, matching the documented hardware erratum in the comments.

Suspend preparation checks the number of nested IRQs configured for wake, enables or disables wake on the parent TWL IRQ accordingly, then disables the parent IRQ. Post-suspend re-enables the parent IRQ.

## Dependencies
- TWL I2C register helpers and register definitions from `<linux/mfd/twl.h>` and `twl-core.h`.
- Linux IRQ domain, nested IRQ, threaded IRQ, and PM notifier APIs.
- Device-tree matching to select the correct TWL6030 versus TWL6032 mapping table.

## Integration Points
- The TWL core calls `twl6030_init_irq()`/`twl6030_exit_irq()` during core device lifetime.
- TWL child drivers consume nested IRQs through the created IRQ domain and module interrupt offsets.
- Child wake settings flow through `twl6030_irq_set_wake()` into a parent wake reference count used by the PM notifier.

## Risks
- `twl6030_irq` is a single global pointer, so the implementation assumes one active TWL6030 IRQ controller instance.
- `twl6030_interrupt_mask()` and `twl6030_interrupt_unmask()` OR together read/write return values; a failed read can still be followed by a write using an uninitialized or stale local byte.
- `twl6030_exit_irq()` intentionally does not remove the IRQ domain or nested descriptors because child devices may retain allocated virtual IRQs.
- The mask helpers appear to read from `REG_INT_STS_A + offset` while comments refer to mask registers, so callers must pass offsets consistent with the TWL register layout.

## Test/Build Signals
- Build coverage depends on the TWL MFD configuration that includes TWL6030 IRQ support.
- Runtime signals are `dev_info()` reporting nested PIH IRQ setup, I2C warning logs during status read/clear failures, and missing nested IRQ mapping errors.
- Suspend/resume testing should verify parent IRQ wake behavior with nested wake users enabled and disabled.
