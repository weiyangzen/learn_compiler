# Research: sources/linux/drivers/irqchip/irq-mtk-cirq.c

## Purpose
This driver supports the MediaTek CIRQ low-power interrupt collector. It mirrors a configured external GIC SPI range, records interrupts during suspend, and flushes them back to the parent interrupt controller on resume.

## Important APIs/Data Structures
`enum mtk_cirq_regoffs_index` indexes register offsets, with v1 and v2 offset tables. `struct mtk_cirq_chip_data` stores the base, external IRQ start/end, offsets table, and domain. `mtk_cirq_chip` implements mask, unmask, EOI, type configuration, retrigger, and optional affinity delegation.

## Control Flow
`mtk_cirq_of_init()` finds the parent domain, maps registers, reads `mediatek,ext-irq-range`, selects the offset table by compatible, creates a hierarchy sized to the external range, and registers syscore PM hooks. Allocation validates a GIC SPI three-cell spec within the configured range, maps child hwirq as `param[1] - ext_irq_start`, assigns the CIRQ chip, and allocates the parent with the original fwspec. Suspend walks every supported hwirq, preserves pending unmasked parent interrupts, acknowledges other CIRQ statuses, and enables edge-only recording. Resume flushes recorded interrupts and disables CIRQ.

## Dependencies
It depends on OF irqchip init, hierarchical GIC domains, syscore suspend/resume, parent irqchip state queries, MMIO accessors, and compatible-specific register layouts.

## Integration Points
Registered compatible is `"mediatek,mtk-cirq"` with specific matches for MT2701, MT8135, MT8173, and MT8192 providing offset tables. It is inserted between external SPI consumers and the GIC parent.

## Risks
`cirq_data` is global, assuming one active CIRQ. Suspend logic depends on parent `IRQCHIP_STATE_PENDING` and `MASKED` support. Unsupported trigger types fall through to parent type setting without local rejection, so parent errors become the primary validation.

## Test/Build Signals
Signals include valid external IRQ range mapping, type register writes for all four basic trigger modes, suspend preserving pending unmasked interrupts, and resume flushing recorded interrupts exactly once.
