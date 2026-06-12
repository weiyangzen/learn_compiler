# Research: sources/linux/drivers/soc/renesas/r9a08g045-sysc.c

## Purpose
Supplies RZ/G3S-specific system-controller metadata to the shared Renesas RZ SYSC core, including SoC identification masks and the readable/writeable register whitelist.

## Important APIs/Data Structures
- `rzg3s_sysc_soc_id_init_data` identifies family `RZ/G3S`, expected product ID `0x85e0447`, DEVID offset `0xa04`, and revision/specific-ID masks.
- `rzg3s_regmap_readable_reg()` whitelists XSPI, GETH, PCIe, I2C/I3C, USB power-ready, and PCIe reset/status registers.
- `rzg3s_regmap_writeable_reg()` allows writes to selected configuration/control registers but excludes monitor/error monitor and Ethernet config read-only entries.
- Exported `rzg3s_sysc_init_data` is consumed by `rz-sysc.c`.

## Control Flow
The file has no probe. At build time it exports init data; at runtime the shared RZ SYSC driver selects this data from its match table, uses the ID fields for SoC registration, and attaches the readable/writeable callbacks to a regmap.

## Dependencies
Depends on `rz-sysc.h`, bitmask helpers, and the shared RZ SYSC core being built with `CONFIG_SYSC_R9A08G045`.

## Integration Points
Integrates with compatible `renesas,r9a08g045-sysc` through the core match table. Other drivers can access whitelisted registers through the syscon regmap registered by `rz-sysc.c`.

## Risks
Incorrect whitelist entries can block legitimate syscon users or expose unsafe writes. Product-ID mismatch handling lives in the core and will reject hardware if the ID constant or mask is wrong.

## Test/Build Signals
Build with `CONFIG_SYSC_R9A08G045`. Runtime validation is successful RZ/G3S detection, no SoC mismatch warning, and syscon clients able to access only expected registers up to `0xe20`.
