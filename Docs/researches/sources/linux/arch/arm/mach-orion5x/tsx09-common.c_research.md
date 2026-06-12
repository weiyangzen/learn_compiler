# Research: sources/linux/arch/arm/mach-orion5x/tsx09-common.c

## Purpose
- Common helpers for QNAP TS-x09 Orion5x boards. The file provides the UART-driven power-off sequence, a shared Ethernet platform-data block, and a NOR scan routine that extracts the MAC address from the vendor configuration area.

## Important APIs/Data Structures
- Prominent symbols in this file include `qnap_tsx09_power_off`, `qnap_tsx09_eth_data`, `UART1_REG`.

## Control Flow
- Runtime behavior is centered on `qnap_tsx09_power_off()`, `qnap_tsx09_parse_hex_nibble()`, `qnap_tsx09_parse_hex_byte()`, `qnap_tsx09_check_mac_addr()`, `qnap_tsx09_find_mac_addr()`.

## Dependencies
- Local dependencies visible in this file are `orion5x.h`, `tsx09-common.h`, `common.h`.
- External dependencies are mostly Linux core headers for `linux/kernel.h`, `linux/pci.h`, `linux/mv643xx_eth.h`, `linux/timex.h`, `linux/serial_reg.h`, `orion5x.h`, `tsx09-common.h`, `common.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- The main risk is maintenance drift in old machine code that depends on compile-time constants more than runtime discovery.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
