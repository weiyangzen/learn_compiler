# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_dump.c

## Purpose
This debug-only file dumps AIC94xx sequencer and received-frame state to the kernel log. It gives developers visibility into central sequencer (CSEQ), link sequencer (LSEQ), CIO registers, scratch memory, and received SAS/STP frame content when `ASD_DEBUG` is enabled.

## Important APIs/data structures
Public functions under `ASD_DEBUG` are `asd_dump_seq_state()` and `asd_dump_frame_rcvd()`. The main static data structure is `LSEQmCIOREGS[]`, a table of LSEQ CIO register names, offsets, widths, and mode masks. Helper macros such as `PRINT_REG_*`, `PRINT_CREG_*`, `PRINT_MREG_*`, `PRINT_MIS_*`, and `PRINT_LMIP_*` format typed register and scratch reads. Internal dump helpers include `asd_dump_cseq_state()`, `asd_print_lseq_cio_reg()`, and `asd_dump_lseq_state()`.

## Control flow
`asd_dump_seq_state()` always dumps CSEQ state, then iterates requested LSEQ bits with `for_each_sequencer()` and calls `asd_dump_lseq_state()`. CSEQ/LSEQ dump functions print groups of ARP2, IOP, CIO, MIP, and MDP registers using register accessor helpers. `asd_dump_frame_rcvd()` identifies the protocol from a done-list status byte, locks `frame_rcvd_lock`, and prints the frame buffer in four-byte chunks.

## Dependencies
The file depends on `ASD_DEBUG`; when debug is off, `aic94xx_dump.h` provides no-op inline replacements instead. It includes PCI, driver, register, generated register-definition, SAS-layout, and dump headers. All actual hardware access goes through `asd_read_reg_byte/word/dword()` from `aic94xx_reg.c`.

## Integration points
Error paths in `aic94xx_hwi.c` call `asd_dump_seq_state()` for DMA/sequencer diagnostics. PHY event handling can call `asd_dump_frame_rcvd()` after a received frame is stored. The dump functions share register constants generated/defined in `aic94xx_reg_def.h` and the `for_each_sequencer` macro from `aic94xx_hwi.h`.

## Risks
This file performs many register reads from interrupt/error contexts, so debug dumps can be expensive and noisy. Register tables must match hardware generation; wrong offsets or mode masks would mislead diagnosis or touch unintended registers. `asd_dump_frame_rcvd()` assumes the frame buffer size is a multiple of four for its print loop. Debug-only compilation means non-debug builds do not exercise this code.

## Test/build signals
Build signals should include `CONFIG_AIC94XX_DEBUG=y` and `n` builds, ensuring both real and no-op declarations resolve. Runtime debug validation can induce or simulate sequencer errors and verify CSEQ/LSEQ dump sections, selected LSEQ masks, and received-frame logging without lockdep or register-access warnings.
