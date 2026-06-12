# Research: sources/linux/drivers/net/wireless/intersil/p54/p54spi.c

## Purpose
This file implements the SPI front end for Prism54/stlc45xx p54 devices. It manages GPIO power/IRQ lines, SPI register access, DMA-style firmware upload and frame transfer, firmware and EEPROM loading, interrupt-driven work processing, and registration with the common p54 mac80211 layer.

## Important APIs/data structures
The module registers `p54spi_driver` via `module_spi_driver()`. Important functions include `p54spi_probe()`, `p54spi_remove()`, `p54spi_op_start()`, `p54spi_op_stop()`, `p54spi_op_tx()`, `p54spi_work()`, `p54spi_rx()`, `p54spi_tx_frame()`, `p54spi_upload_firmware()`, `p54spi_request_firmware()`, and `p54spi_request_eeprom()`. It uses `struct p54s_priv`, `struct p54s_dma_regs`, and `struct p54s_tx_info` from `p54spi.h`.

## Control flow
Probe allocates common p54 state, configures 16-bit SPI transfers and max speed, requests power/IRQ GPIOs, requests an IRQ with `IRQF_NO_AUTOEN`, initializes work/locks/completions, installs common bus hooks, loads/parses `3826.arm`, loads/parses `3826.eeprom` or an optional fallback, and registers common mac80211 state.

Start powers the chip, uploads firmware in chunks through SPI DMA registers, enables interrupts, boots from RAM, and waits for a READY completion. The GPIO IRQ queues work. Work reads host interrupt bits, handles READY state transitions, services UPDATE/SW_UPDATE by receiving frames, and drains pending TX frames. TX queues SKBs on a list embedded in `rate_driver_data`, then work wakes the chip, writes the frame to firmware memory at the request ID address, waits for `WR_READY`, frees control SKBs when appropriate, and sleeps the chip. Stop powers off, clears pending TX, marks firmware off, and cancels work.

## Dependencies
The file depends on SPI core, GPIO APIs, IRQ handling, firmware loader, p54 common/LMAC APIs, optional `p54spi_eeprom.h` under `CONFIG_P54_SPI_DEFAULT_EEPROM`, workqueues, mutexes, spinlocks, and completions.

## Integration points
It provides `open`, `stop`, and `tx` callbacks for `main.c`. It calls `p54_parse_firmware()`, `p54_parse_eeprom()`, `p54_register_common()`, `p54_unregister_common()`, `p54_rx()`, and `p54_free_skb()`. Kconfig controls optional fallback EEPROM inclusion.

## Risks
GPIO numbers are module parameters rather than platform data, so board configuration errors can prevent power or interrupts. SPI operations ignore direct `spi_sync()` return values in low-level helpers, reducing error visibility. TX list entries are stored inside SKB control data and must fit exactly. Power, IRQ enable/disable, work cancellation, and firmware state changes must remain serialized by `mutex` and `tx_lock`.

## Test/build signals
Build signals require `CONFIG_P54_SPI` and SPI master support, producing `p54spi`; optional fallback EEPROM depends on `CONFIG_P54_SPI_DEFAULT_EEPROM`. Runtime signals include successful loading of `3826.arm`, user or fallback EEPROM parse, READY interrupt completion, RX/TX work activity, and no `INT_READY`, `WR_READY`, or DMA permission timeout logs.
