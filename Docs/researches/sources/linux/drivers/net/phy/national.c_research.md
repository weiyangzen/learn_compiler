# Research: sources/linux/drivers/net/phy/national.c

## Purpose
`national.c` is a compact phylib driver for the National Semiconductor DP83865 gigabit PHY. Its main responsibilities are initial proprietary configuration, interrupt masking/acknowledgement, and registration of the DP83865 PHY ID.

## Important APIs/data structures
The driver uses `dp83865_driver[]` with callbacks `ns_config_init()`, `ns_config_intr()`, and `ns_handle_interrupt()`. Key registers are `DP83865_INT_STATUS`, `DP83865_INT_MASK`, `DP83865_INT_CLEAR`, expanded memory access registers `NS_EXP_MEM_CTL`, `NS_EXP_MEM_DATA`, `NS_EXP_MEM_ADD`, and `LED_CTRL_REG`. The small `enum hdx_loopback` names the enable/disable state used when configuring 10BASE-T half-duplex loopback behavior.

## Control flow
Initialization calls `ns_giga_speed_fallback()` to enable fallback behavior while temporarily powering down through `MII_BMCR`, then calls `ns_10_base_t_hdx_loopack()` to disable 10BASE-T half-duplex loopback using the expanded memory window. It finishes by acknowledging interrupts. Interrupt configuration acknowledges any pending status before enabling the default mask, or disables the mask before acknowledging on shutdown. The interrupt handler reads status, ignores unrelated IRQs, writes the clear register for active bits except reserved low bits, and triggers the phylib state machine.

## Dependencies
The file depends on phylib, MII register helpers, Linux module infrastructure, and ethtool/netdevice headers. It uses only standard Clause 22 `phy_read()`/`phy_write()` access and does not depend on local helper files.

## Integration points
`module_phy_driver(dp83865_driver)` registers the PHY driver, while `ns_tbl` exports the MDIO match table. The link state machine is integrated through `phy_trigger_machine()`. Interrupt consumers use `config_intr` and `handle_interrupt`; there are no custom ethtool statistics, hwmon, cable test, or PTP hooks.

## Risks
Expanded memory accesses are not locked, so the path assumes phylib serializes relevant driver callbacks. `ns_exp_read()` returns `u8` even though `phy_read()` returns an `int`, so negative errors would be truncated in that helper. Interrupt clear writes mask out reserved bits, but unexpected status layouts could still cause missed events. Initialization writes proprietary values with limited validation.

## Test/build signals
Build signals are successful compilation of the driver and MDIO device table. Runtime signals include DP83865 probe, expected fallback and loopback configuration after init, clean interrupt enable/disable, no interrupt storms, and link transitions causing phylib state updates.
