# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio.c

## Purpose
`mlxbf_gige_mdio.c` implements the MDIO bus for BlueField Gigabit Ethernet. It abstracts BF2/BF3 gateway register layouts, computes MDC timing from core PLL registers, implements Clause 22 reads/writes, configures the MDIO controller, and registers/unregisters the `mii_bus`.

## Important APIs And Data Structures
- `mlxbf_gige_mdio_gw_t[]` maps hardware versions to `struct mlxbf_gige_mdio_gw` field definitions.
- `calculate_i1clk()` derives the internal clock from mapped PLL registers.
- `mdio_period_map()` converts the target MDC period into the hardware divider value.
- `mlxbf_gige_mdio_create_cmd()` packs a read/write command using the selected gateway field masks/shifts.
- `mlxbf_gige_mdio_read()` and `mlxbf_gige_mdio_write()` are `mii_bus` callbacks.
- `mlxbf_gige_mdio_probe()` and `mlxbf_gige_mdio_remove()` manage mappings and bus lifetime.

## Control Flow
Probe maps MDIO and clock resources, selects the gateway layout from `priv->hw_version`, allocates a `mii_bus`, assigns read/write methods and parent data, configures controller timing, then registers the bus with firmware/ACPI node information. Remove unregisters/frees the bus and unmaps resources.

A read or write creates a gateway command, writes it to the gateway register with the busy bit set, polls until the busy bit clears, and either returns read data or write status. BF3 has a separate read-data register while BF2 reads data from the gateway register field.

## Dependencies
- Linux MDIO/PHYLIB APIs, platform resources, ACPI/property helpers, IO mapping, delay/poll helpers, and bitfield macros.
- BF2/BF3 MDIO field definitions in `mlxbf_gige_mdio_bf2.h` and `mlxbf_gige_mdio_bf3.h`.
- Hardware-version and resource indexes from `mlxbf_gige.h` and register definitions from `mlxbf_gige_regs.h`.

## Integration Points
- `mlxbf_gige_main.c` calls MDIO probe before connecting the PHY and removes it during driver cleanup.
- PHYLIB uses the registered `mii_bus` for PHY discovery, link status, and configuration.
- Hardware-version-specific link configuration in main depends on MDIO access working.

## Risks
- PLL-derived timing must be correct; bad MDC timing can make PHY access unreliable.
- Busy polling needs bounded timeout behavior or MDIO transactions can hang the netdev path.
- BF2 and BF3 register layouts differ; selecting the wrong gateway layout corrupts commands.
- Resource mapping order and cleanup must match probe failures to avoid stale mappings.

## Test/Build Signals
- Build coverage includes MDIO callbacks resolving in the composite driver.
- Runtime signals include successful PHY discovery, `phy_mii_ioctl()` access, link negotiation, and timeout/error logs for MDIO transactions.
- Validation should cover BF2 and BF3 hardware, read/write paths, probe failure unwinds, and bus removal after netdev unregister.
