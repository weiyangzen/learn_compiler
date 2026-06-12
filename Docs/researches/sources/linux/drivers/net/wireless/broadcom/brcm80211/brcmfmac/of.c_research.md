# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.c

## Purpose

`of.c` reads Open Firmware/device-tree properties for brcmfmac platform data. It configures board identity, Apple-specific antenna and calibration data, optional country-code mapping, LPO clock enablement, MAC address, SDIO drive strength, and SDIO out-of-band interrupt metadata.

## Important APIs/Data Structures

- `brcmf_of_probe` is the exported probe helper for device-tree-backed devices.
- `brcmf_of_get_country_codes` parses `brcm,ccode-map` strings and `brcm,ccode-map-trivial`.
- It fills fields in `struct brcmf_mp_device`, especially `board_type`, `antenna_sku`, `cal_blob`, `cal_size`, `country_codes`, `trivial_ccode_map`, `mac`, and `bus.sdio` OOB/drive-strength members.
- It allocates `struct brcmfmac_pd_cc` with `devm_kzalloc` and per-entry `struct brcmfmac_pd_cc_entry` data.

## Control Flow

Probe first reads `brcm,board-type`, `apple,antenna-sku`, and `brcm,cal-blob`. If no explicit board type exists, it reads the root node's first `compatible` string, duplicates it with device-managed memory, replaces `/` with `-`, and stores it as board type.

The helper then requests an optional enabled `lpo` clock at 32768 Hz. If the device node is absent or not compatible with `brcm,bcm4329-fmac`, it returns success after generic board/clock processing. Compatible nodes get country-code parsing and MAC-address lookup; `-EPROBE_DEFER` from `of_get_mac_address` is propagated.

For SDIO only, it reads `brcm,drive-strength` and optionally parses/maps the first interrupt. A mapped interrupt records OOB support, IRQ number, and trigger flags in SDIO platform settings.

## Dependencies

This file depends on Linux OF helpers (`of_property_*`, `of_find_node_by_path`, `of_get_property`, `of_irq_parse_one`, `of_get_mac_address`), IRQ mapping, clocks, device-managed allocation, and string replacement. Internal dependencies include `defs.h`, `debug.h`, `core.h`, `common.h`, and `of.h`.

## Integration Points

Bus/device probe code calls `brcmf_of_probe` before firmware selection and bus setup consume the populated `brcmf_mp_device`. Country-code data integrates with regulatory configuration. Board type affects firmware/NVRAM naming. SDIO settings feed drive strength and OOB IRQ setup. Apple-specific properties provide board and calibration inputs for Apple ARM64 systems.

## Risks

Country-code parsing accepts fixed `%2c-%2c-%d` strings; malformed entries log errors but still leave allocated table entries. Board-type fallback silently returns success if root compatible duplication fails. Interrupt mapping failures are logged but non-fatal, so OOB IRQ may be unavailable without failing probe. Clock errors are fatal, so clock-provider deferral or errors directly block attach.

## Test/Build Signals

Build signals require `CONFIG_OF` paths and clock/OF headers to compile. Runtime signals include correct board-type selection, successful optional LPO clock handling, MAC-address population or probe deferral, country-code map allocation, and SDIO OOB IRQ configuration on compatible nodes. Device-tree tests should cover missing optional properties, malformed country map strings, Apple board properties, and non-SDIO bus types.
