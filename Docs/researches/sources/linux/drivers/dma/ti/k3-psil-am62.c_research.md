# Research: sources/linux/drivers/dma/ti/k3-psil-am62.c

## Purpose
This file defines the AM62 PSI-L endpoint map used by the K3 PSI-L library. It is pure data-plus-macros: a catalog of AM62 source and destination thread IDs and their endpoint configuration templates for SAUL, PDMA, CPSW3G, MCASP, and CSI2RX traffic.

## Important APIs/Data Structures
- Helper macros:
  - `PSIL_PDMA_XY_PKT`: packet-mode PDMA endpoint with unmapped/default flow placeholders.
  - `PSIL_ETHERNET`: native packet endpoint with EPIB, 16-byte PSD, mapped channel, and flow range.
  - `PSIL_SAUL`: native secure accelerator endpoint with 64-byte PSD and optional `notdpkt`.
  - `PSIL_PDMA_MCASP`: PDMA endpoint tuned for 32-bit burst-oriented MCASP access.
  - `PSIL_CSI2RX`: native CSI2RX sink endpoint.
- Data objects: `am62_src_ep_map[]`, `am62_dst_ep_map[]`, and exported `struct psil_ep_map am62_ep_map`.

## Control Flow
- No executable logic beyond static initialization.
- Source-map entries model RX (`DMA_DEV_TO_MEM`) endpoints, while destination-map entries model TX (`DMA_MEM_TO_DEV`) endpoints.
- The final `am62_ep_map` bundles both arrays and their element counts for `k3-psil.c`.

## Dependencies
- `k3-psil-priv.h` for `struct psil_ep`, `struct psil_ep_map`, and endpoint-config type definitions.
- The generic lookup logic in `k3-psil.c`, which consumes this map by SoC family name `"am62"`.

## Integration Points
- Provides AM62-specific PSI-L metadata used indirectly by K3 UDMA clients after `soc_device_match` selects this map.
- Encodes fixed channel/flow relationships for CPSW3G and SAUL endpoints that upper DMA code relies on without recomputing them.

## Risks
- The map is handwritten and large enough that thread ID or flow-range typos would compile cleanly but misroute DMA at runtime.
- Unlike some other SoCs, this file includes explicit destination entries for packet and Ethernet paths, so divergence between symmetric src/dst definitions is possible.
- `mapped_channel_id` and `default_flow_id` are semantic contracts with downstream DMA/RM code; incorrect values would surface only under hardware use.

## Test/Build Signals
- Build signal is successful linkage of `am62_ep_map` into `k3-psil-lib.o`.
- Runtime signal is successful lookup of AM62-family thread IDs by `psil_get_ep_config`.

