# Research: sources/linux/drivers/mfd/mt6397-irq.c

## Purpose
This file implements interrupt handling for older MediaTek PMICs in the MT6397 MFD family, including MT6323, MT6328, MT6331, MT6391, and MT6397. It creates a nested IRQ domain over two or three 16-bit interrupt status/control registers and supports suspend wake masks.

## Important APIs and Data Structures
`mt6397_irq_chip` provides bus lock/sync, enable/disable, and optional wake control. Per-chip register addresses are stored in `struct mt6397_chip` arrays `int_con[]` and `int_status[]`. `mt6397_irq_domain_ops` maps hardware IRQs to nested Linux IRQs. The public initializer is `mt6397_irq_init()`.

## Control Flow
`mt6397_irq_init()` initializes the IRQ mutex, selects interrupt control and status registers based on `chip->chip_id`, masks all sources by writing zero to control registers, sets up a PM notifier, creates a linear IRQ domain, requests the parent threaded IRQ, and registers the PM notifier. Enable/disable operations update `irq_masks_cur`; sync unlock writes all mask registers. The parent IRQ thread reads each status register, dispatches set bits with `handle_nested_irq()`, and writes the status value back to ack. The PM notifier writes `wake_mask[]` before suspend and restores `irq_masks_cur[]` after resume while toggling parent IRQ wake.

## Dependencies
The file depends on MediaTek PMIC register headers, regmap, IRQ domains, suspend notifier APIs, and `struct mt6397_chip` from public MT6397 core headers.

## Integration Points
`mt6397-core.c` selects this initializer for MT6323, MT6328, MT6331, MT6391, and MT6397 compatible devices. Child MFD resources are mapped against the created IRQ domain.

## Risks
The PM notifier is registered but not explicitly unregistered in this file. `enable_irq_wake()` and `disable_irq_wake()` return values are ignored. IRQ mask semantics are inverted compared with many controllers: enable sets bits in `irq_masks_cur`, disable clears bits; maintainers must preserve that hardware meaning. Status is acked after nested dispatch, which can retrigger level events if child state remains active.

## Test and Build Signals
Build with MT6397 MFD support. Runtime tests should exercise key and RTC IRQs, per-chip variants with two and three interrupt banks, and suspend wake mask behavior.
