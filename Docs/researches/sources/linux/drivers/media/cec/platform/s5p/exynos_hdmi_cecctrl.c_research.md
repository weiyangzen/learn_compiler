# Research: sources/linux/drivers/media/cec/platform/s5p/exynos_hdmi_cecctrl.c

## Purpose
This file implements low-level register operations for the Samsung S5P/Exynos HDMI CEC block. It is the hardware access layer for the CEC framework-facing `s5p_cec.c` driver.

## Important APIs/Data Structures
The public helper API includes `s5p_cec_set_divider`, `s5p_cec_enable_rx`, interrupt mask/unmask helpers, reset helpers, `s5p_cec_threshold`, `s5p_cec_copy_packet`, `s5p_cec_set_addr`, `s5p_cec_get_status`, pending-bit clear helpers, and `s5p_cec_get_rx_buf`. It uses `struct s5p_cec_dev` for register base, PMU regmap, clock, and message state.

## Control Flow
Adapter enable in `s5p_cec.c` calls reset, divider, threshold, interrupt unmask, and RX enable helpers. Transmit calls `s5p_cec_copy_packet`, which writes payload bytes, byte count, retry count, and starts transmission. IRQ handling calls status and clear helpers; RX completion uses `s5p_cec_get_rx_buf` to copy from hardware RX buffers into a CEC message.

## Dependencies
This file depends on MMIO register definitions from `regs-cec.h`, device state from `s5p_cec.h`, and regmap access to the Samsung PMU/system controller for reset and HDMI CEC clock gating behavior.

## Integration Points
It is linked with `s5p_cec.c` by the local Makefile as part of `s5p-cec.o`. The helpers are private to this driver directory and form the integration boundary between CEC framework logic and register programming.

## Risks
Divider and threshold constants are fixed for the expected 24 MHz input. Buffer copying assumes message sizes bounded by the caller and hardware FIFOs. Reset/pending-bit ordering is important: stale IRQ bits or unmasked interrupts can cause duplicate or missed completion reports.

## Test/Build Signals
Build success verifies all helper definitions match `exynos_hdmi_cec.h`. Runtime signals are correct reset behavior, TX_DONE/TX_NACK/TX_ERROR status interpretation, RX buffer delivery, and no interrupt storms after pending-bit clears.
