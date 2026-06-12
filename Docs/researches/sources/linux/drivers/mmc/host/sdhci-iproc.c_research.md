# Research: sources/linux/drivers/mmc/host/sdhci-iproc.c

## Purpose
`sdhci-iproc.c` supports Broadcom iProc, BCM2835/BCM2711, and related Arasan SDHCI integrations. It provides platform data per SoC, workarounds for 32-bit-only register access and close successive writes, synthesized capabilities for controllers with missing caps registers, OF/ACPI matching, and generic SDHCI platform registration.

## Important APIs and Data Structures
- `struct sdhci_iproc_data` points to `sdhci_pltfm_data` and optionally supplies synthetic `caps`, `caps1`, MMC caps, and a `missing_caps` flag.
- `struct sdhci_iproc_host` stores match data plus shadowed command and block registers for the 32-bit write workaround.
- `sdhci_iproc_32only_ops` overrides read/write byte/word/long operations to perform 32-bit accesses and shadow `SDHCI_BLOCK_SIZE`, `SDHCI_BLOCK_COUNT`, and `SDHCI_TRANSFER_MODE` until `SDHCI_COMMAND` is written.
- SoC data blocks describe Cygnus, generic iProc, BCM2835, BCM2711, BCM7211A0, and ACPI-only variants.
- `sdhci_iproc_bcm2711_get_min_clock` raises BCM2711 minimum clock to 200 kHz to avoid hangs with a high core clock and very low bus clock.

## Control Flow
Probe gets match data from OF or ACPI, initializes an SDHCI platform host with the selected platform data and private storage, parses MMC OF data, reads common SDHCI properties, applies match-specific MMC caps, enables an OF clock when present, injects synthetic capabilities through `__sdhci_read_caps` when `missing_caps` is set, and registers the host with `sdhci_add_host`.

For 32-bit-only variants, SDHCI 8-bit and 16-bit accessors read/modify/write aligned 32-bit words. Writes to block size/count and transfer mode are shadowed to avoid back-to-back writes that the Arasan integration can lose at low SD clocks. When the command register is written, the driver flushes the shadowed block register and writes transfer mode plus command as a single 32-bit value.

## Dependencies
The driver depends on `sdhci-pltfm.h`, OF and ACPI match APIs, Linux clocks, MMIO accessors, delays, and MMC/SDHCI core. ACPI IDs are compiled under `CONFIG_ACPI`.

## Integration Points
- OF compatibles include `"brcm,bcm2835-sdhci"`, `"brcm,bcm2711-emmc2"`, `"brcm,sdhci-iproc-cygnus"`, `"brcm,sdhci-iproc"`, and `"brcm,bcm7211a0-sdhci"`.
- ACPI IDs include `BRCM5871`, `BRCM5872`, `BCM2847`, and `BRCME88C`.
- Generic integration uses `sdhci_pltfm_init`, `mmc_of_parse`, `sdhci_get_property`, `__sdhci_read_caps`, `sdhci_add_host`, `sdhci_pltfm_remove`, and `sdhci_pltfm_pmops`.
- Shutdown delegates to `sdhci_pltfm_suspend`.

## Risks
- The 32-bit shadow workaround is tightly coupled to SDHCI command sequencing; unexpected core write order could leave stale transfer or block settings.
- Low-clock write delays are based on `host->clock`; if clock state is stale, write timing protection may be too short.
- Synthetic capabilities must match actual hardware; wrong caps can advertise unsupported voltage, DMA, DDR, or block-size features.
- BCM2711 minimum-clock workaround trades off low-frequency probing behavior for avoiding controller hangs.
- OF path enables a clock but ACPI path relies on firmware-provided resources/capabilities for some variants.

## Test and Build Signals
- Build coverage requires iProc SDHCI, SDHCI platform, OF, optional ACPI, clock framework, and MMC core.
- Runtime signals include successful probe for each compatible/ACPI ID, correct synthetic caps on missing-cap controllers, stable low-clock command issuance on 32-bit-only variants, BCM2711 minimum clock behavior, and suspend/shutdown through platform helpers.
- Stress tests should issue multi-block transfers at low initialization clocks, exercise command sequencing around block/count/mode writes, and verify advertised caps against actual card negotiation on each SoC family.
