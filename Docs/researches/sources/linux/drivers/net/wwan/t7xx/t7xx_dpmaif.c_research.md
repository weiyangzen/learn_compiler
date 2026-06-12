# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_dpmaif.c

## Purpose
Implements low-level DPMAIF hardware programming for the T7xx data plane. It initializes hardware, configures UL DRB and DL BAT/fragment/PIT tables, manages DPMAIF interrupt masks/status decoding, updates producer counts, reads hardware indices, and stops or starts all TX/RX queues.

## Important APIs/Data Structures
Exports `t7xx_dpmaif_hw_init`, `t7xx_dpmaif_start_hw`, `t7xx_dpmaif_hw_stop_all_txq`, `t7xx_dpmaif_hw_stop_all_rxq`, interrupt clear/unmask/get helpers, UL DRB count/index helpers, DL BAT/FRG/PIT add and index helpers, and `t7xx_dpmaif_ul_clr_done`. Key structures are `struct dpmaif_hw_info`, `struct dpmaif_hw_params`, `struct dpmaif_isr_en_mask`, `struct dpmaif_hw_intr_st_para`, `struct dpmaif_ul`, and `struct dpmaif_dl`.

## Control Flow
Hardware initialization resets DPMAIF, clears SRAM, configures PCIe mode and clocks, initializes interrupt masks, copies queue DMA addresses/counts from `dpmaif_hw_params`, configures DL HPC aggregation and BAT/FRG/PIT state, configures UL DRB queues, and signals init done. Interrupt collection reads UL/DL status, suppresses already-masked done bits, decodes status into typed events, masks queue-done or error interrupts that need bottom-half handling, clears status registers, and returns event count. Runtime APIs add UL descriptors, add DL BAT/FRG/PIT credits, read hardware ring indices, and stop queues by disabling arbitration/BAT and polling idle bits.

## Dependencies
Depends on T7xx register definitions from `t7xx_reg.h`, Linux MMIO polling helpers, bitfield helpers, device logging, and DPMAIF constants from `t7xx_dpmaif.h`.

## Integration Points
Called by `t7xx_hif_dpmaif.c` and RX/TX HIF files. It is the hardware-facing backend for DPMAIF NAPI receive, TX completion, modem state transitions, and PM suspend/resume.

## Risks
This file is register-sequence sensitive. Poll timeouts can leave queues partially initialized or stopped. `t7xx_dpmaif_init_intr` updates multiple mask fields, and naming around `ap_ul_l2intr_en_msk` versus DL masks is easy to misuse. Stop loops use very high spin counts and can delay shutdown on stuck hardware. BAT/PIT add operations must be synchronized with software ring indices to avoid data loss.

## Test/Build Signals
Builds with `mtk_t7xx`. Hardware tests should cover DPMAIF init, queue start/stop, UL done interrupts, DL Q0/Q1 done and PIT-count errors, BAT/FRG credit refill, hardware/software index matching, suspend/resume, and modem exception stop paths. Runtime logs identify timeout failures such as "DPMAIF HW config failed", "DL BAT not ready", and "Failed to stop RX/TX".
