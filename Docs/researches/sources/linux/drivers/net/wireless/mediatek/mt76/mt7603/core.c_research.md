# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/core.c

## Purpose
This file contains small MT7603 core glue for RX interrupt completion, top-level interrupt handling, and register remapping through the PCIe remap window.

## Important APIs/Data Structures
- `mt7603_rx_poll_complete()` re-enables RX-done interrupts after NAPI has drained a queue.
- `mt7603_irq_handler()` acknowledges and dispatches MT7603 interrupt sources.
- `mt7603_reg_map()` programs `MT_MCU_PCIE_REMAP_2` and returns the mapped window address for high physical register ranges.

## Control Flow
The interrupt handler reads and clears `MT_INT_SOURCE_CSR`, ignores interrupts before initialization, intersects with the software IRQ mask, handles MAC IRQ3 pre-TBTT/TBTT subevents, disables TX/RX done interrupts before scheduling NAPI, and returns `IRQ_HANDLED`. RX NAPI completion calls back into this file to re-enable the relevant RX interrupt.

## Dependencies
It depends on mt76 tracepoints, mt7603 register definitions, tasklets, NAPI scheduling, the common IRQ-mask helper, and the underlying bus ops saved in `dev->bus_ops`.

## Integration Points
Bus frontends install `mt7603_irq_handler()` as the device IRQ handler. `beacon.c` provides the pre-TBTT tasklet scheduled here, and common mac80211 CSA helpers are invoked on TBTT completion.

## Risks
Interrupt bits are acknowledged before initialization checks; incorrect masks can drop events or cause interrupt storms. Register remap is a shared hardware window, so callers must use it synchronously and not assume multiple high address mappings persist.

## Test/Build Signals
Runtime signals include RX/TX NAPI scheduling after interrupts, pre-TBTT tasklet execution during AP mode, CSA finish on TBTT, and correct access to high registers through `mt7603_reg_map()`.
