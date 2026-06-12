# Research: sources/linux/drivers/soc/mediatek/mtk-devapc.c

## Purpose
This file implements the MediaTek Device APC violation reporting driver. It unmasks access-protection violation interrupts, shifts violation debug data out of hardware, logs the violation source, and clears status.

## Important APIs/Data Structures
`struct mtk_devapc_context` stores the device, mapped infra register base, clock, and SoC data. `struct mtk_devapc_regs_ofs` defines register offsets, while `struct mtk_devapc_data` stores the number of violation indexes. `struct mtk_devapc_vio_dbgs` decodes debug fields such as master ID, domain ID, read/write flags, and address high bits.

## Control Flow
Probe maps registers with `of_iomap()`, parses the IRQ, enables the infra clock, requests the violation IRQ, stores driver data, and calls `start_devapc()`. The IRQ handler loops through `devapc_sync_vio_dbg()`, extracts/logs each violation, and clears violation status. Remove masks interrupts and unmaps registers.

## Dependencies
The driver depends on platform device probing, device tree resources/IRQs, clocks, interrupt handling, and MMIO polling. It supports `"mediatek,mt6779-devapc"` and `"mediatek,mt8186-devapc"` with shared register offsets but different violation counts.

## Integration Points
DEVAPC integrates with SoC infrastructure register space and logs violations to the kernel log. It is selected through `CONFIG_MTK_DEVAPC` and bound by device-tree compatible strings.

## Risks
The loops in mask/clear helpers depend on correct `vio_idx_num` arithmetic; an incorrect count can leave status bits uncleared or touch wrong registers. IRQ logging is informational and does not enforce policy by itself. Probe uses manual `of_iomap()`/`iounmap()` rather than devm-managed mapping.

## Test/Build Signals
Build with `CONFIG_MTK_DEVAPC`. Runtime signals include successful clock enable, IRQ registration, and readable logs showing write/read violation type, bus ID, domain ID, and violation address after a controlled violation.
