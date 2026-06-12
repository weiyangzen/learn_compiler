# Research: sources/linux/drivers/media/tuners/mt2060_priv.h

## Purpose
`mt2060_priv.h` defines the private register map, chip ID, and per-device state used by `mt2060.c`. It also documents the inferred MT2060 register fields used by the driver.

## Important APIs and Data Structures
- Register constants such as `REG_PART_REV`, `REG_LO1C1`, `REG_LO2C3`, `REG_LO_STATUS`, `REG_MISC_CTRL`, `REG_VGAG`, and `REG_LOTO` map chip subaddresses.
- `PART_REV` is the expected part/revision byte, `0x63`.
- `struct mt2060_priv` stores the active config, I2C adapter/client, embedded config for I2C-client mode, maximum I2C write span, cached tuned frequency, IF1 frequency, calibration value `fmfreq`, and a boolean `sleep` switch.
- The disabled `MT2060_SPURCHECK` define controls optional spur-avoidance code in the C file.

## Control Flow
The header has no functions. Its constants drive chip identification, PLL programming, calibration, and power-management writes in `mt2060.c`.

## Dependencies
It depends on declarations from `mt2060.h` and kernel I2C types through the including C file. The private state is coupled to both the legacy attach path and the I2C-client probe path.

## Integration Points
Only the MT2060 implementation should include this header. External board drivers should use `mt2060.h` instead. The `sleep` field is an internal integration switch that enables deeper sleep only when the driver has I2C-client ownership.

## Risks
The register map includes unknown and inferred fields, so changes require hardware validation. `PART_REV` limits the driver to one part/revision value. Enabling `MT2060_SPURCHECK` changes tuning behavior but is explicitly described as unconvincing.

## Test and Build Signals
Build signals are internal compile coverage from `mt2060.c`. Runtime validation is indirect: chip ID matching, calibration status, PLL lock bits, and sleep/init register writes all depend on these definitions.
