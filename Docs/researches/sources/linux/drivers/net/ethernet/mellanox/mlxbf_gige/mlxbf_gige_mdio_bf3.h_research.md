# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio_bf3.h

## Purpose
`mlxbf_gige_mdio_bf3.h` defines BlueField-3 MDIO gateway register offsets, read-data register location, configuration registers, field masks/shifts, and default timing values for the shared MDIO code.

## Important APIs And Data Structures
- `MLXBF3_GIGE_MDIO_GW_OFFSET`, `MLXBF3_GIGE_MDIO_DATA_READ`, and `MLXBF3_GIGE_MDIO_CFG_REG*` define BF3 register locations.
- Gateway masks/shifts cover ST1, opcode, partad, devad, data, and busy fields.
- Read-data masks/shifts describe the separate BF3 data-read register.
- Configuration masks and `MLXBF3_GIGE_MDIO_CFG_VAL` describe BF3 MDIO mode, clock divider, and sampling.

## Control Flow
This header provides constants only. `mlxbf_gige_mdio.c` selects them for BF3 hardware, writes BF3 configuration registers, packs gateway commands, and reads results from the BF3 read-data path.

## Dependencies
- `linux/bitfield.h` for field helpers.
- Shared MDIO implementation and hardware-version detection in the BlueField GigE driver.
- PHYLIB accesses mediated through the selected BF3 gateway layout.

## Integration Points
- BF3 platform probe uses these definitions to make MDIO bus operations work.
- PHY link setup in `mlxbf_gige_main.c` relies on MDIO reads/writes built from these fields.
- Ettool/MII ioctl operations use the same bus callbacks.

## Risks
- BF3 separates read data from the gateway command register; using BF2 assumptions would return invalid data.
- Clock-divider and sample-point constants are hardware sensitive.
- Field definitions must stay consistent with silicon documentation and any future BF3 revisions.

## Test/Build Signals
- Build coverage comes through `mlxbf_gige_mdio.c`.
- Runtime validation includes BF3 PHY ID reads, link negotiation, MII ioctl reads/writes, and absence of busy-poll timeouts.
- Cross-version tests should prove BF2 and BF3 select different gateway descriptions.
