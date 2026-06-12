# Research: sources/linux/drivers/net/wireless/ath/ath9k/reg_mci.h

## Purpose
`reg_mci.h` defines the MCI register map used by ath9k for WLAN/Bluetooth coexistence messaging and scheduling. It covers MCI command registers, message payloads, interrupts, Bluetooth priority/frequency tables, coexistence weights, and debug counters.

## Important APIs/Data Structures
- The file is a macro-only hardware contract.
- `AR_MCI_COMMAND0`, `AR_MCI_COMMAND1`, and `AR_MCI_COMMAND2` define command submission and reset/request-wakeup controls.
- `AR_MCI_RX_CTRL`, `AR_MCI_TX_CTRL`, `AR_MCI_GPM_*`, `AR_MCI_TX_PAYLOAD*`, and `AR_MCI_CPU_INT` describe message transport state.
- `AR_MCI_INTERRUPT_*` and `AR_MCI_INTERRUPT_RX_MSG_*` masks define global MCI interrupt causes and received message classes.
- `AR_MCI_RX_STATUS`, `AR_MCI_CONT_STATUS`, `AR_MCI_BT_PRI*`, `AR_MCI_WL_FREQ*`, and `AR_MCI_HW_SCHD_TBL_*` expose coexistence schedule and priority status.
- `AR_BTCOEX_CTRL*`, `AR_BTCOEX_WL_WEIGHTS*`, `AR_BTCOEX_MAX_TXPWR(_x)`, and `AR_BTCOEX_MAX_RFGAIN(_x)` define Bluetooth coexistence policy controls.
- Aggregate masks such as `AR_MCI_INTERRUPT_DEFAULT`, `AR_MCI_INTERRUPT_MSG_FAIL_MASK`, `AR_MCI_INTERRUPT_RX_HW_MSG_MASK`, and `AR_MCI_INTERRUPT_RX_MSG_DEFAULT` provide common interrupt sets.

## Control Flow
There is no direct C control flow. The intended hardware flow is: format a command/header/length, update payload or control registers, enable default interrupts, handle message-done or RX-message interrupts, inspect status/debug registers, and reset TX/RX paths when needed.

## Dependencies
- Consumers require register access helpers and chip-support logic that knows when MCI exists.
- MCI fields integrate with Bluetooth coexistence logic and with AIC interrupt bits, including `AR_MCI_INTERRUPT_BB_AIC_IRQ`.

## Integration Points
- MCI support code uses this header to exchange WLAN/BT coordination messages, maintain schedule tables, and react to remote sleep/wake updates.
- Bluetooth coexistence policy code programs `AR_BTCOEX_CTRL*`, weights, TX power thresholds, LNA timeout, and RF gain controls.
- Interrupt handlers use the default and failure masks to enable, classify, and recover from MCI events.

## Risks
- Interrupt masks are dense and include both transport failures and coexistence events; enabling the wrong combination can hide failures or create interrupt storms.
- Several fields represent hardware message protocol state. Mismatched length/header programming can desynchronize MCI with the Bluetooth side.
- Register availability is chip-specific, so unguarded use on unsupported revisions can break initialization or coexistence.

## Test/Build Signals
- Build coverage should include ath9k MCI and Bluetooth coexistence code paths.
- Runtime signals include successful MCI initialization, expected interrupt delivery, no message-failure mask churn, and correct behavior during Bluetooth activity.
- Hardware validation should include suspend/wake and remote sleep/wake transitions because those use multiple MCI status and interrupt bits.
