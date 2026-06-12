# Research: sources/linux/drivers/media/cec/platform/stm32/stm32-cec.c

## Purpose
This file implements the STMicroelectronics STM32 CEC platform driver. It uses regmap-backed MMIO, clock management, and interrupt-driven byte transfer to expose the STM32 CEC controller to the Linux CEC framework.

## Important APIs/Data Structures
`struct stm32_cec` stores the adapter, device, two clocks, optional reset-control pointer, regmap, IRQ status, RX/TX messages, and TX byte count. Adapter callbacks are `stm32_cec_adap_enable`, `stm32_cec_adap_log_addr`, and `stm32_cec_adap_transmit`. Register constants cover CR, CFGR, TXDR, RXDR, ISR, IER, TX/RX interrupt flags, and logical address bits.

## Control Flow
Probe maps MMIO through `devm_regmap_init_mmio_clk`, requests a threaded IRQ, prepares clocks, allocates/registers the adapter, initializes hardware, and stores drvdata. Adapter enable turns clocks and CECEN on/off. Transmit copies the message, sets TXEOM for one-byte messages, starts TXSOM, writes the header, then later TXBR interrupts feed remaining bytes. RXBR appends bytes, RXEND delivers a message, and error flags reset the RX length.

## Dependencies
It depends on platform/OF probing, regmap, CEC core, clocks `cec` and optional `hdmi-cec`, threaded IRQs, and kernel bitfield helpers. It does not use a CEC notifier yet, instead advertising physical address capability.

## Integration Points
The OF compatible is `st,stm32-cec`; adapter name is `stm32-cec`. The capabilities include defaults, physical address handling, and monitor-all mode.

## Risks
`stm32_cec_adap_log_addr` ignores the return from `regmap_read_poll_timeout`, so a busy transmitter could still proceed to reconfigure. RX appends bytes without an explicit local length cap beyond CEC framework assumptions. Optional `clk_hdmi_cec` handling calls clock helpers on possibly error-encoded pointers in cleanup paths.

## Test/Build Signals
Build success requires `CONFIG_CEC_STM32` plus regmap/clock support. Runtime signals include successful probe, clock enable/disable, byte-by-byte TX completion, RXEND delivery, and valid logical address programming under active transfer conditions.
