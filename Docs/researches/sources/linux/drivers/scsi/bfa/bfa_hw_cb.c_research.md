# Research: sources/linux/drivers/scsi/bfa/bfa_hw_cb.c

## Purpose
`bfa_hw_cb.c` contains Crossbow ASIC interrupt-register and MSI-X helper code for the QLogic/Brocade BFA Fibre Channel driver. It does not own the full IOC or FC transport lifecycle; instead it fills the hardware-specific interrupt behavior used by the common BFA IOC/IOCFC layer.

## Important APIs/data structures
- `bfa_hwcb_reginit(struct bfa_s *bfa)` maps `struct bfa_iocfc_regs_s` interrupt status and mask pointers to function-specific BAR0 offsets.
- `bfa_hwcb_isr_mode_set(struct bfa_s *bfa, bfa_boolean_t msix)` installs queue acknowledgement methods into `bfa->iocfc.hwif`.
- `bfa_hwcb_msix_getvecs()`, `bfa_hwcb_msix_init()`, `bfa_hwcb_msix_ctrl_install()`, `bfa_hwcb_msix_queue_install()`, `bfa_hwcb_msix_uninstall()`, and `bfa_hwcb_msix_get_rme_range()` describe and populate the Crossbow MSI-X vector model.
- Static helpers `bfa_hwcb_reqq_ack_msix()`, `bfa_hwcb_rspq_ack_msix()`, `bfa_hwcb_rspq_ack()`, and `bfa_hwcb_msix_dummy()` implement acknowledgement or placeholder handler behavior.
- The main data surfaces are `struct bfa_s`, `struct bfa_iocfc_regs_s`, `bfa->iocfc.bfa_regs`, `bfa->iocfc.hwif`, and `bfa->msix.handler[]`.

## Control flow
During hardware setup, common code calls `bfa_hwcb_reginit()` after IOC BARs and PCI function identity are known. Function 0 uses `HOSTFN0_INT_STATUS` and `HOSTFN0_INT_MSK`; other functions use `HOSTFN1_INT_STATUS` and `HOSTFN1_INT_MSK`.

For MSI-X discovery, `bfa_hwcb_msix_getvecs()` builds a bitmap with four CPE request queues, four RME response queues, one mailbox vector for the current function, and shared error vectors. It reports `__HFN_NUMINTS` as the required multi-vector count. `bfa_hwcb_msix_init()` records the selected vector count and resets every handler slot to the dummy function. Control-install then assigns non-queue vectors either to `bfa_msix_all()` in single-vector mode or to `bfa_msix_lpu_err()` in multi-vector mode. Queue-install assigns queue vectors to either `bfa_msix_all()` or the separate request/response queue handlers.

Queue acknowledgements differ by interrupt mode. In MSI-X mode, request acknowledgements write the CPE queue interrupt bit to the interrupt status register, while response acknowledgements write the RME queue interrupt bit and update the RME consumer index only when it changed. In non-MSI-X mode, request queue acknowledgement is left NULL and response queue acknowledgement only writes the consumer index when needed.

## Dependencies
The file includes `bfad_drv.h`, `bfa_modules.h`, and `bfi_reg.h`. It relies on BAR access through `bfa_ioc_bar0()`, PCI function lookup through `bfa_ioc_pcifn()`, queue index macros such as `CPE_Q_NUM()` and `RME_Q_NUM()`, interrupt bit definitions such as `__HFN_INT_CPE_Q0`, and MMIO primitives `readl()`/`writel()`.

## Integration points
This file is part of the ASIC-specific hardware layer selected by IOC setup for Crossbow adapters. Its register pointers are consumed by IOCFC interrupt processing. Its MSI-X handler table entries point into common BFA interrupt routines (`bfa_msix_all`, `bfa_msix_reqq`, `bfa_msix_rspq`, and `bfa_msix_lpu_err`). Its acknowledgement hooks are installed into `bfa->iocfc.hwif`, allowing generic queue code to acknowledge queue progress without embedding Crossbow register details.

## Risks
The vector bitmap and handler index ranges must match Crossbow firmware and interrupt-register definitions. An incorrect function number mapping would acknowledge or mask the wrong host-function interrupt registers. The response queue acknowledgement intentionally skips redundant CI writes; if a caller passes a stale `ci`, firmware/driver queue synchronization can stall. Single-vector and multi-vector modes share the same handler array, so uninstall must run before partial reinstall to avoid stale handlers after reconfiguration.

## Test/build signals
Build coverage requires this file to compile with the BFA SCSI driver objects that provide `struct bfa_s`, `struct bfa_iocfc_regs_s`, `bfa_msix_*` handlers, and register constants. Runtime signals include correct MSI-X vector count/bitmap reporting for function 0 and function 1, queue interrupts reaching the expected handlers, response queue CI writes only when the consumer index changes, and no warnings from `bfa_hwcb_msix_init()` when configured with either one vector or the full Crossbow vector set.
