# Research: sources/linux/drivers/mfd/intel-m10-bmc-spi.c

## Purpose
This file implements the SPI transport for Intel MAX 10 BMC devices such as N3000, D5005, and N5010 boards. It creates an SPI Avalon-MM regmap, validates supported firmware/hardware, and registers board-specific MFD children through the common core.

## Important APIs/Data Structures
`intel_m10bmc_regmap_config` defines a 32-bit register/32-bit value SPI AVMM regmap with explicit readable/writable ranges. `m10bmc_n3000_csr_map` maps common CSR offsets for version, MAC, doorbell, authentication, flash staging, and RSU fields. Platform info records select child cells and handshake ranges.

## Control Flow
`intel_m10_bmc_spi_probe()` allocates `intel_m10bmc`, initializes the SPI regmap, stores driver data, calls `check_m10bmc_version()` to reject legacy BMC firmware, and delegates common setup to `m10bmc_dev_init()`.

## Dependencies
It depends on SPI, regmap SPI AVMM support, MFD core, common M10 BMC definitions, and the `INTEL_M10_BMC_CORE` namespace.

## Integration Points
SPI IDs `m10-n3000`, `m10-d5005`, and `m10-n5010` select different child sets: N3000 adds hwmon, retimer, and secure update; D5005 adds hwmon and secure update; N5010 adds hwmon only.

## Risks
Access tables must cover every register needed by children. Version filtering assumes new supported devices return `M10BMC_N3000_VER_LEGACY_INVALID` from the legacy register.

## Test/Build Signals
Build signals include the SPI device table and namespace import. Runtime signals include successful legacy-version rejection/acceptance, sysfs attributes from the core, and expected child platform devices.
