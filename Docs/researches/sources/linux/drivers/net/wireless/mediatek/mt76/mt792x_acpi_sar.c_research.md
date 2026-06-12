# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.c

## Purpose
This file parses MT792x ACPI SAR/country-policy tables and applies them to transmit power and 6 GHz/5.9 GHz/11be capability decisions. It handles ACPI methods `MTCL`, `MTDS`, `MTGS`, and `MTFG`.

## Important APIs/Data Structures
Public APIs are `mt792x_init_acpi_sar()`, `mt792x_init_acpi_sar_power()`, `mt792x_acpi_get_flags()`, and `mt792x_acpi_get_mtcl_conf()`. Internal code uses country-code lists, `mt792x_acpi_sar`, dynamic SAR tables, geographic SAR tables, country-list v1/v2/v3 structures, and flag tables from `mt792x_acpi_sar.h`.

## Control Flow
`mt792x_acpi_read()` locates and evaluates an ACPI method, validates a package of integers, allocates a byte table, and copies values. Init reads MTCL first to determine version, then reads dynamic SAR, optional geographic SAR, and optional flags, storing the result in `phy.acpisar`. SAR power initialization walks cfg80211 SAR frequency ranges and sets each mt76 frequency-range power to the minimum of user/default power and ACPI/geo limits. MTCL lookup maps alpha2 country codes into bitmap row/column positions and combines v3 BE policy with older 6 GHz/5.9 GHz policy.

## Dependencies
It depends on Linux ACPI APIs, cfg80211 SAR capability structures, mt76 frequency-range power storage, DFS region values, and the table layouts declared in `mt792x_acpi_sar.h`.

## Integration Points
MT7925 regulatory code calls `mt792x_acpi_get_mtcl_conf()` to decide EHT and channel availability. SAR initialization feeds later `set_tx_sar_pwr` calls through `phy->mt76->frp`.

## Risks
ACPI tables are firmware/platform-provided and heavily versioned. Length validation protects against malformed data, but country-code mapping must remain synchronized with table definitions. If `wiphy->sar_capa` is absent, range power returns a permissive value.

## Test/Build Signals
Build requires `CONFIG_ACPI` for the real implementation. Runtime signals include successful ACPI method parsing, non-null `phy.acpisar`, correct per-band SAR reductions, valid MTCL config for alpha2 codes, and graceful no-op behavior when ACPI tables are missing.
