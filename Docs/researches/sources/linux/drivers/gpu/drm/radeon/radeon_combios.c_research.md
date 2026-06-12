# Research: sources/linux/drivers/gpu/drm/radeon/radeon_combios.c

## Purpose
This file implements legacy Radeon COMBIOS support for pre-ATOM and bridge-era ASICs. It locates tables in the video BIOS, derives display connector and encoder topology, reads panel/DAC/TMDS/clock/power data, executes BIOS initialization command tables, and keeps legacy BIOS scratch registers synchronized with DRM connector and encoder state.

## Important APIs/Data Structures
- `combios_get_table_offset()` is the central table locator for absolute and relative COMBIOS table IDs.
- `radeon_combios_i2c_init()`, `combios_setup_i2c_bus()`, and `radeon_combios_get_i2c_info_from_table()` create legacy DDC/I2C bus records.
- `radeon_combios_get_clock_info()`, `radeon_combios_get_power_modes()`, and `radeon_combios_sideport_present()` populate clock, power-management, thermal, and integrated-memory facts in `struct radeon_device`.
- `radeon_combios_get_primary_dac_info()`, `radeon_combios_get_tv_dac_info()`, `radeon_combios_get_lvds_info()`, `radeon_legacy_get_tmds_info_from_combios()`, and external TMDS helpers allocate encoder-private configuration structures.
- `radeon_get_legacy_connector_info_from_table()` and `radeon_get_legacy_connector_info_from_bios()` create DRM connectors/encoders using `radeon_add_legacy_encoder()`, `radeon_add_legacy_connector()`, and `radeon_link_encoder_connector()`.
- `radeon_combios_asic_init()` interprets COMBIOS register scripts through `combios_parse_mmio_table()`, `combios_parse_pll_table()`, and `combios_parse_ram_reset_table()`.
- Key data includes `enum radeon_combios_table_offset`, legacy DDC/connector enums, `struct radeon_i2c_bus_rec`, `struct radeon_hpd`, `struct radeon_encoder_*` private records, and BIOS scratch registers.

## Control Flow
Most entry points begin by finding a COMBIOS table offset, then read little-endian BIOS fields with `RBIOS*` helpers and fall back to defaults or quirks when fields are missing. I2C initialization builds a fixed set of legacy DDC buses, with family-specific GPIO register and hardware-I2C capability selection.

Connector discovery follows two paths. The static-table path chooses a board connector table from module settings, PowerPC platform detection, PCI IDs, or a generic fallback, then explicitly adds known connector/encoder combinations. The BIOS path parses up to four COMBIOS connector entries, applies board-specific quirks, maps legacy connector IDs to DRM connector types and ATOM device masks, adds LVDS/TV extras where tables exist, and finally links encoders to connectors.

ASIC initialization runs BIOS-provided MMIO/PLL scripts in a fixed sequence: ASIC init 1, PLL init, ASIC init 2, optional discrete-memory init/reset/init 3/init 4, CONFIG_MEMSIZE programming, and dynamic-clock setup unless a known resume quirk disables it. Scratch-register helpers later mark driver-loaded, output-lock, connection, CRTC assignment, and DPMS state bits for legacy firmware cooperation.

## Dependencies
This file depends on Radeon core state in `radeon.h`, legacy encoder definitions, DRM connector/EDID structures, PCI IDs, Radeon register access macros, I2C helpers, and optional PowerMac Open Firmware platform detection. It also calls connector/encoder creation functions implemented outside this file and shares hardcoded EDID data with the connector code.

## Integration Points
The mode-setting initialization path uses this file when `rdev->is_atom_bios` is false or when legacy data is needed for old boards. Connector setup integrates with `radeon_connectors.c` through `radeon_add_legacy_connector()` and BIOS hardcoded EDID retrieval. Encoder setup uses the private DAC, LVDS, TMDS, and TV structures filled here. Resume and early device initialization integrate through COMBIOS ASIC scripts and scratch-register initialization.

## Risks
COMBIOS data is board-specific and often unreliable, so the file contains many PCI/platform quirks and conservative fallbacks. Table parsing relies on fixed offsets and revision checks; malformed BIOS data can produce bad clocks, connector topology, or register writes. ASIC init scripts write directly to MMIO/PLL/memory registers and can hang specific boards, as reflected by explicit dynamic-clock skip quirks. External TMDS setup mixes register writes, I2C writes, and delays, so missing bus data or unknown command IDs can leave displays dark.

## Test/Build Signals
Build signals include successful compilation with Radeon legacy encoder, DRM EDID, PCI, I2C, and optional PowerMac headers. Runtime signals include correct legacy connector enumeration, valid hardcoded EDID validation, sane PLL/default clock logs, panel size detection for LVDS, expected BIOS scratch register updates during hotplug/modeset, successful resume on quirked RS4xx systems, and absence of invalid connector or unknown COMBIOS command errors in dmesg.
