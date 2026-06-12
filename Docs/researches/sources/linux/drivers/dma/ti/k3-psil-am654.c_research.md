# Research: sources/linux/drivers/dma/ti/k3-psil-am654.c

## Purpose
This file defines the AM654 PSI-L endpoint map for AM65x-class K3 devices. It describes native Ethernet and SA2UL endpoints plus PDMA groups for McASP, SPI, USART, and MCU peripherals.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_ETHERNET`, `PSIL_SA2UL`.
- Static maps: `am654_src_ep_map[]`, `am654_dst_ep_map[]`.
- Exported object: `struct psil_ep_map am654_ep_map`.

## Control Flow
- Static source entries cover SA2UL RX, three PRU ICSSG instances, PDMA groups for audio/SPI/USART, CPSW0, and MCU PDMA peripherals.
- Static destination entries cover SA2UL TX plus PRU ICSSG and CPSW0 Ethernet egress endpoints.
- `am654_ep_map` packages the two arrays for the generic PSI-L selector.

## Dependencies
- `k3-psil-priv.h` and the shared selector in `k3-psil.c`.

## Integration Points
- Selected by the SoC lookup table when the family string is `AM65X`.
- Provides one of the broadest early K3 endpoint maps and acts as the PSI-L metadata foundation for AM65x UDMA integrations.

## Risks
- The map uses mostly symmetric native or PDMA definitions without explicit mapped-channel IDs for Ethernet, unlike later SoCs; consumers must derive the right semantics from endpoint type alone.
- Because the map is static data, regressions are likely to be introduced by table edits rather than code flow changes and are hard to catch without hardware coverage.

## Test/Build Signals
- Build signal: `am654_ep_map` must link into the PSI-L library and satisfy the `AM65X` entry in `k3_soc_devices`.
- Runtime signal: thread lookups for PRU/CPSW/MCU ranges succeed after SoC-family selection.

