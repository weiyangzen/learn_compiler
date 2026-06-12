# Research: sources/linux/drivers/media/pci/cx18/cx18-irq.h

## Purpose
This header defines CX23418 interrupt register addresses and I2C hardware interrupt bits, and declares the cx18 PCI IRQ handler.

## Important APIs/Data Structures
Constants include `HW2_I2C1_INT`, `HW2_I2C2_INT`, `HW2_INT_CLR_STATUS`, `HW2_INT_MASK5_PCI`, `SW1_INT_SET/STATUS/ENABLE_PCI`, and `SW2_INT_SET/STATUS/ENABLE_CPU/ENABLE_PCI`. The public function is `cx18_irq_handler()`.

## Control Flow
No runtime flow exists in the header. The constants are used by IO, I2C, firmware, mailbox, and IRQ implementation code to enable, clear, and signal interrupts.

## Dependencies
It requires `irqreturn_t` to be visible from Linux interrupt headers in the including context.

## Integration Points
`cx18-io.c` uses the register constants for mask management. `cx18-mailbox.c` uses `SW1_INT_SET` and `SW2_INT_SET` for firmware mailbox signaling/acks. `cx18-driver.c` registers the declared handler.

## Risks
Wrong register offsets or bit definitions would break firmware communication or prevent interrupt clearing. Because these are low-level constants, mistakes can manifest as timeouts rather than compile failures.

## Test/Build Signals
Build confirms handler signature visibility. Runtime validation includes successful mailbox wait wakeups and no stale uncleared interrupt status.
