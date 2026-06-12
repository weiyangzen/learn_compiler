# Research: sources/linux/drivers/dma/ti/k3-psil-j784s4.c

## Purpose
This file defines the J784S4 PSI-L endpoint map. It is a large static description of McASP, multiple SPI/USART PDMA groups, several CSI2RX banks, main-domain CPSW2G/CPSW9G and SA2UL, plus MCU-domain CPSW, PDMA, ADC, and SA2UL endpoints.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_PDMA_MCASP`, `PSIL_ETHERNET`, `PSIL_SA2UL`, `PSIL_CSI2RX`.
- Static maps: `j784s4_src_ep_map[]`, `j784s4_dst_ep_map[]`.
- Exported object: `struct psil_ep_map j784s4_ep_map`.

## Control Flow
- Static source entries enumerate RX-side threads for audio, SPI/UART PDMA, CSI2RX banks, main-domain Ethernet/accelerator, and MCU peripherals.
- Static destination entries enumerate TX-side threads for main-domain Ethernet, main SA2UL, SPI PDMA groups, MCU Ethernet/PDMA, and MCU SA2UL.
- `j784s4_ep_map` packages these arrays for generic lookup.

## Dependencies
- `k3-psil-priv.h` and runtime SoC-family selection in `k3-psil.c`.

## Integration Points
- Selected for the `J784S4` family.
- Provides one of the richest endpoint inventories in the PSI-L library, spanning both large main-domain networking blocks and MCU subsystems.

## Risks
- Very large CSI2RX and PDMA tables are easy to corrupt with off-by-one or duplicate IDs.
- Main-domain and MCU-domain resources coexist in the same file; accidental edits can blur domain boundaries.
- Since the file is pure static data, automated build coverage is limited to syntax/link validation rather than semantic validation.

## Test/Build Signals
- Build signal: `j784s4_ep_map` compiles and links into `k3-psil-lib.o`.
- Runtime signal: `psil_get_ep_config` resolves the extended J784S4 CSI2RX ranges and multiple Ethernet domains after SoC match.

