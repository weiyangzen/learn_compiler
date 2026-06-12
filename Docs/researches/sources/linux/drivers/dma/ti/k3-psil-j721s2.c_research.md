# Research: sources/linux/drivers/dma/ti/k3-psil-j721s2.c

## Purpose
This file defines the J721S2 PSI-L endpoint map. It covers McASP, SPI/USART PDMA groups, a main-domain CPSW2G port, CSI2RX, main and MCU SA2UL, CPSW0, and MCU peripheral endpoints.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_PDMA_MCASP`, `PSIL_ETHERNET`, `PSIL_SA2UL`, `PSIL_CSI2RX`.
- Static maps: `j721s2_src_ep_map[]`, `j721s2_dst_ep_map[]`.
- Exported object: `struct psil_ep_map j721s2_ep_map`.

## Control Flow
- Static source entries define RX thread IDs for PDMA, Ethernet, CSI2RX, main SA2UL, CPSW0, and MCU peripherals.
- Static destination entries define TX thread IDs for main SA2UL, CPSW0, main-domain CPSW2G, and MCU SA2UL.
- `j721s2_ep_map` passes both arrays and counts to the shared runtime selector.

## Dependencies
- Private PSI-L definitions and the `J721S2` runtime family match.

## Integration Points
- Used by `k3-psil.c` when the machine family is `J721S2`.
- Distinguishes main-domain vs MCU-domain secure accelerator threads, which downstream DMA consumers can configure through the same lookup API.

## Risks
- Compared with some other SoCs, destination coverage is intentionally narrower; maintainers must rely on the symmetric fallback rule for absent dst entries where appropriate.
- The map combines similar-but-distinct Ethernet domains (`MAIN_CPSW2G` and `CPSW0`), increasing the chance of channel confusion if thread IDs are edited.

## Test/Build Signals
- Build signal: `j721s2_ep_map` is linked into the PSI-L library.
- Runtime signal: successful lookup for both main and MCU SA2UL thread ranges on J721S2 hardware.

