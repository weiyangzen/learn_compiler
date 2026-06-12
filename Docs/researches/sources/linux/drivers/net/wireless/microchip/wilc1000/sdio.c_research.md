# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/sdio.c

## Purpose
This file implements the SDIO bus binding for the Microchip/Atmel WILC1000/WILC3000 wireless driver. It probes SDIO devices, wires the common WILC cfg80211/netdev layer to an SDIO-backed `wilc_hif_func` table, performs SDIO CCCR/FBR setup, implements register and block access over CMD52/CMD53, handles SDIO interrupts, and participates in suspend/resume power management.

## Important APIs/Data Structures
The private `struct wilc_sdio` stores whether an out-of-band IRQ GPIO is used, the 512-byte SDIO block size, initialization state, and a small shared CMD53 buffer for 32-bit register transfers. `struct sdio_cmd52` and `struct sdio_cmd53` are local descriptors for byte and block transactions. The exported integration object is the static `wilc_hif_sdio` function table, whose methods satisfy the common WILC HIF contract from `wlan.h`.

## Control Flow
`wilc_sdio_probe()` allocates bus private data, initializes the common WILC cfg80211 object, optionally discovers an OF IRQ, enables an optional RTC clock, initializes SDIO, reads the chip ID, registers wiphy, loads the MAC address from NVM, deinitializes the bus, and creates the initial station netdev. Runtime register access chooses CMD52 for vendor CCCR registers `0xf0..0xff` and CMD53 via the CSA window for AHB registers. Block transfers use function 1 when the address is zero and function 0 CSA access for explicit addresses. Interrupt handling releases the SDIO host lock, calls `wilc_handle_isr()`, and reclaims the host lock.

## Dependencies
The file depends on Linux SDIO/MMC APIs, OF IRQ mapping, optional clocks, and the shared WILC files `netdev.h`, `cfg80211.h`, and `wlan.h`. It calls common driver entry points such as `wilc_cfg80211_init()`, `wilc_cfg80211_register()`, `wilc_netdev_ifc_init()`, `wilc_get_chipid()`, `wilc_load_mac_from_nv()`, `wilc_handle_isr()`, `host_sleep_notify()`, and `host_wakeup_notify()`.

## Integration Points
The SDIO driver registers through `module_sdio_driver()`, matches the Microchip WILC SDIO device ID and `microchip,wilc1000` compatible string, and exposes HIF operations consumed by `wlan.c`. Its interrupt, read-size, clear-interrupt, and sync methods map SDIO-specific IRQ flag registers to the common WILC interrupt bits.

## Risks
Initialization and teardown contain many staged resources; failures must keep `cmd53_buf`, wiphy, IRQ mapping, and bus data balanced. CMD52/CMD53 helpers mutate `func->num` and `func->cur_blksize`, so host claiming is critical. Error returns from some reads in interrupt-size paths are not strongly propagated. Chip-specific register mapping differs between WILC1000 and WILC3000, making regressions likely around IRQ GPIO, VMM table selection, and resume.

## Test/Build Signals
Build coverage requires `CONFIG_WILC1000_SDIO` or the equivalent SDIO driver selection in the surrounding tree, plus MMC/SDIO support. Useful runtime signals are successful probe logs, chip ID read, wiphy registration, MAC retrieval, SDIO IRQ claim/release, suspend/resume with `MMC_PM_KEEP_POWER`, and absence of CMD52/CMD53 error logs during firmware download and traffic.
