# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio_bf2.h

## Purpose
`mlxbf_gige_mdio_bf2.h` defines the BlueField-2 MDIO gateway register offsets, bit masks, shifts, and default configuration value used by the shared MDIO implementation.

## Important APIs And Data Structures
- `MLXBF2_GIGE_MDIO_GW_OFFSET` and `MLXBF2_GIGE_MDIO_CFG_OFFSET` locate the BF2 gateway and configuration registers.
- Gateway masks and shifts describe address/data, devad, partad, opcode, ST1, and busy fields.
- Configuration masks describe MDIO mode, voltage/drive behavior, MDC period, and sample points.
- `MLXBF2_GIGE_MDIO_CFG_VAL` builds the default configuration with `FIELD_PREP()`.

## Control Flow
The header is data-only. `mlxbf_gige_mdio.c` imports these constants into the BF2 entry of `mlxbf_gige_mdio_gw_t[]`, then uses the masks/shifts to pack commands and configure the MDIO block.

## Dependencies
- `linux/bitfield.h` for `GENMASK()` and `FIELD_PREP()`.
- Shared MDIO logic in `mlxbf_gige_mdio.c`.
- Hardware-version detection in main/MDIO probe that selects the BF2 layout.

## Integration Points
- BF2 MDIO read/write commands depend on these field definitions.
- PHYLIB indirectly relies on them for all PHY accesses on BF2 platforms.
- Timing setup combines these configuration fields with the period calculation in `mlxbf_gige_mdio.c`.

## Risks
- Any mask/shift mismatch writes incorrect command bits and breaks PHY access.
- Configuration constants bake in electrical/timing assumptions for BF2 hardware.
- The BF2 layout differs from BF3, so accidental reuse on BF3 would fail.

## Test/Build Signals
- Compile coverage comes from including this header in the MDIO C file.
- Runtime validation requires BF2 PHY discovery and Clause 22 read/write operations.
- Debugging signals include MDIO poll timeouts or invalid PHY IDs when fields are wrong.
