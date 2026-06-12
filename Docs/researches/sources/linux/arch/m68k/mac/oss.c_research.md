# Research: sources/linux/arch/m68k/mac/oss.c

## Purpose
This file manages the Operating System Services (OSS) chip used on the Macintosh IIfx, replacing VIA2 functionality and providing programmable interrupt level routing.

## Important APIs/Data Structures
Important globals are `oss_present` and `volatile struct mac_oss *oss`. Public entry points are `oss_init()`, `oss_register_interrupts()`, `oss_irq_enable()`, and `oss_irq_disable()`. Private chained handlers `oss_iopism_irq()`, `oss_scsi_irq()`, `oss_nubus_irq()`, and `oss_iopscc_irq()` translate OSS interrupt groups into the Macintosh synthetic IRQ numbers.

## Control Flow
`oss_init()` is gated strictly to `MAC_MODEL_IIFX`, maps the fixed `OSS_BASE`, marks the controller present, and disables all sources by zeroing every `irq_level[]` slot. `oss_register_interrupts()` then wires autovector levels 1, 2, 3, 4, and 6 to IOP-ISM, SCSI, NuBus, SCC-IOP, and VIA1 dispatchers respectively, and immediately enables the VIA1 source because it lacks a separate machspec child IRQ. `oss_irq_enable()` and `oss_irq_disable()` translate specific Mac IRQs into OSS source indices and program those entries to either the desired autovector level or zero. If the IRQ belongs to source group 1 outside OSS’s private mapping, the request falls through to `via_irq_*`.

## Dependencies
Dependencies are Mac model classification, OSS register definitions, IRQ numbering from `<asm/macints.h>`, and VIA support for the retained VIA1 block.

## Integration Points
`config.c` performs presence detection, `macints.c` chooses OSS instead of VIA2 on IIfx hardware, and `iop.c` depends on the resulting IOP interrupt remapping for ISM and SCC. NuBus interrupt delivery on OSS machines also passes through this controller rather than the VIA2 path.

## Risks
The file assumes IIfx-only applicability and hardcodes an IRQ scheme intended to mimic A/UX-style spacing. Any mismatch between Mac IRQ constants and `irq_level[]` indices would break routing. The comment notes uncertainty around pending-bit clearing semantics, so behavior depends on the hardware deasserting interrupt state after servicing.

## Test/Build Signals
Build signal: successful compilation against OSS register definitions and linkage into Mac IRQ setup. Runtime signals include OSS detection on IIfx, proper chained handler installation, and distinct delivery of ADB, SCSI, NuBus, SCC, and VIA1 interrupts.
