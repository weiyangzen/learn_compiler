# Research: sources/linux/drivers/dma/ti/k3-psil-am64.c

## Purpose
This file defines the AM64 PSI-L endpoint map, describing how SAUL, ICSSG Ethernet, PDMA SPI/USART/ADC, and CPSW2 threads should be configured by the shared K3 PSI-L library.

## Important APIs/Data Structures
- Helper macros: `PSIL_PDMA_XY_TR`, `PSIL_PDMA_XY_PKT`, `PSIL_ETHERNET`, `PSIL_SAUL`.
- Static tables: `am64_src_ep_map[]` and `am64_dst_ep_map[]`.
- Exported map object: `struct psil_ep_map am64_ep_map`.

## Control Flow
- Static initializers enumerate RX/source thread IDs for SAUL, two ICSSG blocks, multiple PDMA groups, ADC transfer-mode endpoints, and CPSW2.
- TX/destination entries cover SAUL, ICSSG, and CPSW2 threads.
- `am64_ep_map` bundles these arrays and their lengths for runtime selection.

## Dependencies
- Private PSI-L definitions from `k3-psil-priv.h`.
- Runtime lookup and SoC selection in `k3-psil.c`.

## Integration Points
- Selected when `k3-psil.c` detects SoC family `AM64X`.
- Carries explicit mapped-channel and flow-range metadata for ICSSG and CPSW2, which downstream K3 DMA code uses to configure native packet paths.

## Risks
- The AM64 source map mixes transfer-mode and packet-mode PDMA endpoints; choosing the wrong helper macro for a new peripheral would change the endpoint semantics materially.
- Destination entries are only defined for Ethernet and SAUL, relying on symmetry or absence for the rest; maintainers need to understand the fallback behavior from the private header.

## Test/Build Signals
- Build signal: exported `am64_ep_map` links successfully.
- Runtime signal: `psil_get_ep_config` on `AM64X` should find both native Ethernet and PDMA endpoint types with the expected packet-mode and flow metadata.

