# Research: sources/linux/drivers/irqchip/irq-davinci-cp-intc.c

## Purpose
This file implements the TI DaVinci Common Platform Interrupt Controller. It initializes the CP_INTC hardware, creates a legacy domain, handles top-level priority-index dispatch, and exposes per-line ack/mask/unmask/type callbacks.

## Important APIs/Data Structures
Global state consists of `davinci_cp_intc_base` and `davinci_cp_intc_irq_domain`. Register helper functions wrap relaxed MMIO reads/writes. `davinci_cp_intc_irq_chip` implements ack, mask, unmask, type setting, and skip-wake behavior.

## Control Flow
OF init reads the register resource and `ti,intc-size`, then `davinci_cp_intc_do_init()` requests and maps memory, disables global/host/system interrupts, clears status, programs default channel maps, allocates descriptors, creates a legacy domain, installs the root handler, and enables global interrupts. The handler reads `PRIO_IDX`, checks the NONE bit, and dispatches the selected hwirq.

## Dependencies
It depends on OF address/property helpers, legacy IRQ domains/descriptors, ARM exception entry, and CP_INTC-specific register layout.

## Integration Points
It binds `ti,cp-intc`. Device-tree interrupt specifiers use `irq_domain_xlate_onetwocell`; child mappings use `handle_edge_irq` by default while trigger type callbacks can program level or edge polarity.

## Risks
Masking temporarily disables host IRQ 1 for unclear hardware reasons. Error paths after descriptor allocation/domain creation do not fully unwind previous mappings. The handler only reports spurious priority-index reads once.

## Test/Build Signals
Runtime signals include successful memory reservation/remap, descriptor allocation for `ti,intc-size`, global enable at the end of init, valid dispatch from `PRIO_IDX`, and correct polarity/type register changes for each supported trigger.
