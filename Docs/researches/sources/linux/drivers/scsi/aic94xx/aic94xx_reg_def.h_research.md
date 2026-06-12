# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_reg_def.h

## Purpose

`aic94xx_reg_def.h` is the low-level register map for the Adaptec AIC94xx SAS/SATA controller. It names MMIO, PCI configuration, central sequencer, link sequencer, scratch RAM, PHY/OOB, DMA, interrupt, and timer registers, plus the bit fields used to program and interpret them.

The file is a hardware contract rather than executable code. Other aic94xx files use these macros to pause sequencers, download firmware, initialize scratch pages, handle PHY events, access flash/OCM, and issue link or task-control commands.

## Important APIs and Data Structures

There are no functions or C data structures. The important API surface is macro-based.

Core register families include common COM/CHIM registers such as `COMBIST`, `COMSTAT`, `COMSTATEN`, `CHIMINT`, `CHIMINTEN`, `OVLYDMACTL`, `OVLYDMACNT`, `OVLYDMAADR`, and `SPIODATA`; DCH/context memory registers such as `CMDCTXBASE`, `DEVCTXBASE`, `CTXDOMAIN`, and `DCHCTL`; central sequencer host/CIO registers such as `CARP2CTL`, `CSEQDLCTL`, `SCBPRO`, `CMnINTEN`, and `CM11INTVEC*`; and link sequencer register selectors such as `LmARP2CTL(LinkNum)`, `LmSCRATCH(LinkNum)`, `LmSEQRAM(LinkNum)`, `LmMnINTEN`, `LmPRMSTAT*`, `LmFRMERREN`, and `LmWWN`.

Scratch RAM macros define the shared state layout used by firmware and driver: `CSEQ_Q_EXE_HEAD`, `CSEQ_Q_DONE_HEAD`, `CSEQ_HQ_NEW_POINTER`, `CSEQ_FIRST_INV_SCB_SITE`, `LmSEQ_Q_XMIT_HEAD`, `LmSEQ_FIRST_INV_DDB_SITE`, `LmSEQ_CONNECTION_STATE`, `LmSEQ_DEV_PRES_TMR_TOUT_CONST`, and many related offsets. PHY and OOB macros define link speed masks, reset controls, OOB status bits, and primitive status encodings.

## Control Flow

This header has no runtime control flow. Its logical flow is organized by hardware block: common controller registers, DCH/context memory, ARP2/CIO sequencer register templates, central sequencer definitions, per-link sequencer definitions, PHY control/OOB definitions, PCI-X configuration registers, memory maps, and scratch page layouts.

At runtime, implementation files compose these macros with register accessors. For example, `aic94xx_seq.c` writes `CARP2CTL` and `LmARP2CTL()` to pause sequencers, uses `OVLYDMACTL` for microcode download, initializes `CSEQ_*` and `LmSEQ_*` scratch fields, and writes interrupt vector registers. `aic94xx_scb.c` decodes primitive and OOB values from done-list status blocks using `LmPRMSTAT*`, `CURRENT_*`, and speed/mode constants.

## Dependencies

The macros assume `REG_BASE_ADDR` and related base-address definitions from `aic94xx_reg.h`. Several offsets also depend on standard C helpers such as `offsetof` at use sites, but this file itself is mostly preprocessor constants.

The values are hardware-specific and depend on the AIC94xx sequencer firmware using the same scratch page, DDB, and SCB conventions. They also depend on driver helpers in other files performing correct byte/word/dword MMIO access for each field width.

## Integration Points

Primary integration is with `aic94xx_seq.c`, which consumes nearly every CSEQ/LSEQ scratch and CIO macro during firmware initialization and startup. `aic94xx_sds.c` uses flash, OCM, EXSI, and PCI configuration definitions. `aic94xx_scb.c` uses PHY/OOB, primitive, and link event bits. Task and TMF files indirectly depend on this header through the SCB and sequencer posting infrastructure.

The header also forms the ABI between the host driver and firmware: queue heads/tails, interrupt vectors, context memory addresses, and per-link scratch fields must match the firmware image loaded from `aic94xx-seq.fw`.

## Risks

Incorrect constants can cause silent hardware misprogramming rather than compile failures. A bad scratch offset can corrupt firmware state, while a wrong interrupt bit can mask real completions or report false errors.

Many macros encode width-sensitive registers. Calling code must use byte, word, dword, or address accessors consistently with the macro comments. Endianness is handled in data structures and access helpers, not by this header.

The file is large and mostly untyped, so duplicate names, overlapping offsets, or stale hardware revisions are difficult to detect by static analysis alone.

## Test and Build Signals

Build signals are successful compilation of aic94xx files that include `aic94xx_reg.h` and transitively rely on these definitions. Missing or renamed macros would fail in sequencer setup, SDS flash handling, and SCB event handling.

Runtime signals include successful controller reset, firmware download/verify, sequencer startup, OCM/flash reads, PHY enable/reset, link event reporting, and SCSI I/O completion. Hardware-level validation is needed because most mistakes in this file manifest as device hangs, parity errors, failed firmware verification, or missing interrupts.
