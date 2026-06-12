# Research: sources/linux/drivers/net/dsa/lantiq/lantiq_gswip.c

## Purpose
This file is the platform/MMIO driver for Lantiq/Intel GSWIP switches integrated in VRX200, xRX300, and xRX330 SoCs. It maps the switch register blocks, loads optional internal GPHY firmware, validates SoC switch versions, describes hardware capabilities, and then hands the device to the shared GSWIP DSA core.

## Important APIs/Data Structures
- `struct xway_gphy_match_data` maps FE and GE GPHY firmware names for SoC revisions.
- `gswip_xrx200_phylink_get_caps()` and `gswip_xrx300_phylink_get_caps()` publish per-port interface modes and MAC capabilities.
- `gswip_gphy_fw_*()` functions parse firmware child nodes, allocate aligned DMA memory, write firmware pointers to the RCU syscon, and control GPHY clocks/resets.
- `sw_regmap_config`, `mdio_regmap_config`, and `mii_regmap_config` configure MMIO regmaps for switch, MDIO, and MII blocks.
- `gswip_xrx200` and `gswip_xrx300` are `struct gswip_hw_info` descriptors consumed by the common core.
- `gswip_probe()` is the platform driver probe entry.

## Control Flow
Probe allocates `gswip_priv`, maps three platform resources, initializes regmaps, fetches `hw_info` from OF match data, reads `GSWIP_VERSION`, checks that the compatible matches the detected version, optionally loads all GPHY firmware children, and calls `gswip_probe_common()`. Remove unregisters DSA and releases loaded GPHY firmware state. Shutdown calls `dsa_switch_shutdown()` and clears driver data.

## Dependencies
The file depends on platform devices, MMIO regmap, firmware loading, DMA-coherent allocation, clocks, reset controls, syscon regmap lookup, OF child parsing, and the shared `lantiq_gswip.h` contract. It includes `lantiq_pce.h` for the SoC PCE microcode array.

## Integration Points
Device-tree compatible strings select xRX200 or xRX300 hardware descriptors. GPHY firmware child nodes integrate with firmware files declared via `MODULE_FIRMWARE()`. The common core receives regmaps, max port data, allowed CPU port masks, MII register maps, PCE microcode, and the `DSA_TAG_PROTO_GSWIP` tag protocol.

## Risks
Firmware loading requires persistent 16 KiB-aligned DMA memory and exact firmware names for the detected SoC revision. Version and compatible mismatches abort probe. GPHY reset timing uses conservative sleeps because MDIO detection can fail without delays. Resource cleanup must unwind partially loaded firmware. The source includes a duplicated allocation line in the firmware-list path, which is a build-level issue to watch.

## Test/Build Signals
Build with `CONFIG_NET_DSA_LANTIQ_GSWIP`. Runtime signals include successful MMIO regmap creation, known `GSWIP_VERSION`, firmware load messages absent of errors, DSA switch registration through `gswip_probe_common()`, working CPU port 6 validation, MDIO child bus availability, and correct GSWIP tagged traffic.
