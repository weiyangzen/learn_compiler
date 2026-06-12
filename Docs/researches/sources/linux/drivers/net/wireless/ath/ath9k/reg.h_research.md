# Research: sources/linux/drivers/net/wireless/ath/ath9k/reg.h

## Purpose
`reg.h` is the main ath9k MAC/PCU register map. It gives the rest of ath9k symbolic names for DMA control, interrupt status/masks, QCU/DCU transmit queues, timing, beacon, TSF, sleep, Bluetooth coexistence, WoW power management, and selected PHY calibration registers.

## Important APIs/Data Structures
- This file has no functions or C data structures; the API is a large set of `#define` register offsets, masks, shift constants, and helper macros.
- `AR_CR`, `AR_RXDP`, `AR_TXCFG`, `AR_RXCFG`, `AR_ISR*`, and `AR_IMR*` describe DMA command, RX/TX DMA configuration, and interrupt state.
- `AR_Q*`, `AR_D*`, `AR_QTXDP(_i)`, `AR_QMISC(_i)`, and related QCU/DCU macros describe hardware transmit queues and per-queue contention/retry parameters.
- PCU macros such as `AR_STA_ID*`, `AR_BSS_ID*`, `AR_RX_FILTER`, `AR_DIAG_SW`, `AR_TSF_*`, `AR_SLEEP*`, and `AR_PCU_*` describe station identity, receive filtering, diagnostics, timers, and power-save behavior.
- Bluetooth coexistence and timer macros include `AR_BT_COEX_MODE*`, `AR_BT_COEX_WEIGHT`, `AR_MCI_COEX_WL_WEIGHTS(_i)`, `AR_GEN_TIMERS(_i)`, and `AR_TIMER_MODE`.
- WoW and power-management macros include `AR_PMCTRL_*` and `AR_WOW_BEACON_TIMO_MAX`.

## Control Flow
There is no runtime control flow. Control flow is encoded indirectly through register programming sequences in other ath9k files: callers read, write, set, and clear the named bits to start or stop DMA, arm interrupts, reset TSF, configure queues, and control sleep/WoW behavior.

## Dependencies
- Includes `../reg.h`, which supplies common Atheros register helpers shared outside ath9k.
- Many helper macros depend on hardware-revision predicates such as `AR_SREV_9300_20_OR_LATER(_ah)`, so include order must make those revision macros visible to callers.
- The constants are consumed by low-level register access helpers such as `REG_READ`, `REG_WRITE`, `REG_SET_BIT`, `REG_CLR_BIT`, and `REG_RMW_FIELD` in ath9k hardware code.

## Integration Points
- TX queue management in `xmit.c` relies on QCU/DCU and interrupt definitions through hardware helper calls.
- Interrupt setup/handling code uses the `AR_ISR*` and `AR_IMR*` masks to translate hardware events into driver work.
- Power-save, beacon, WoW, Bluetooth coexistence, calibration, and reset paths use the PCU, timer, PMCTRL, coexistence, and AGC-control fields.
- The register naming is part of the hardware abstraction boundary between ath9k logic and chip-specific register programming.

## Risks
- Incorrect masks or shifts can silently program the wrong hardware bits, causing queue stalls, missed interrupts, bad timing, or power-state failures.
- Revision-dependent offsets such as `AR_CR_RXE(_ah)` and `AR_ISR_S2_S(_ah)` must match the chip generation or register accesses can target the wrong address.
- Several logical areas share nearby addresses and overlapping names; edits require care to avoid duplicating or redefining masks inconsistently.

## Test/Build Signals
- Compile coverage of ath9k hardware, TX/RX, interrupt, beacon, power-save, and WoW paths is the first signal that symbols remain valid.
- Runtime signals include successful device initialization, interrupt delivery, RX/TX queue progress, beacon timing, suspend/resume, and no TX DMA reset errors.
- Hardware-oriented validation is necessary because most failures from this header appear only when specific chips and modes exercise the affected registers.
