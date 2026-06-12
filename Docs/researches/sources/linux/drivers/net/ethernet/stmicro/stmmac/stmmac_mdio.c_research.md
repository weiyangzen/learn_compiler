# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_mdio.c

## Purpose

`stmmac_mdio.c` implements the MDIO/MII bus layer for the STMMAC Ethernet driver. It translates Linux `mii_bus` Clause 22 and Clause 45 read/write requests into Synopsys GMAC/GMAC4/XGMAC register transactions, handles optional PHY reset GPIO sequencing, creates optional XPCS/PCS instances, computes the MDC clock divider, registers and unregisters the MDIO bus, and exports lock helpers for users that need to serialize MDIO-side access.

This file is the bridge between `stmmac_main.c` probe/phylink setup and the kernel PHY/MDIO subsystem.

## Important APIs and Data Structures

- Exported driver APIs are `stmmac_mdio_reset()`, `stmmac_pcs_setup()`, `stmmac_pcs_clean()`, `stmmac_mdio_register()`, `stmmac_mdio_unregister()`, `stmmac_mdio_lock()`, and `stmmac_mdio_unlock()`.
- `struct mii_bus` is allocated in `stmmac_mdio_register()` and receives read/write callbacks according to MAC core type. `new_bus->priv` stores the `net_device`, so callbacks recover `struct stmmac_priv` through `netdev_priv(bus->priv)`.
- `struct stmmac_priv` supplies `ioaddr`, `device`, `hw->mii` register offsets/masks, `plat` configuration, `synopsys_id`, `gmii_address_bus_config`, `mii`, and `hw->xpcs`.
- `struct stmmac_mdio_bus_data` from platform data controls PHY IRQs, PHY/PCS masks, reset requirement, probed PHY IRQ, and whether an MDIO bus exists at all.
- `struct stmmac_clk_rate` tables encode CSR-clock-to-MDC divider mappings for standard GMAC, sun8i, and XGMAC variants.
- XPCS integration uses `struct dw_xpcs` objects created from a firmware `pcs-handle` or an MDIO device selected by `pcs_mask`.

## Control Flow

MDIO operations start with either GMAC-style accessors or XGMAC2-specific accessors. All register transactions first call `pm_runtime_resume_and_get(priv->device)` and eventually call `pm_runtime_put(priv->device)`, ensuring the MAC register block is powered for MDIO access.

For GMAC/GMAC4, `stmmac_mdio_read_c22()`, `stmmac_mdio_write_c22()`, `stmmac_mdio_read_c45()`, and `stmmac_mdio_write_c45()` build command bits and delegate to `stmmac_mdio_read()` or `stmmac_mdio_write()`. Those wrappers call `stmmac_mdio_access()`, which waits for `MII_ADDR_GBUSY` to clear, formats the address with `stmmac_mdio_format_addr()`, writes the data and address registers, waits for completion, and returns read data or status.

For XGMAC, `stmmac_xgmac2_c22_format()` and `stmmac_xgmac2_c45_format()` program `XGMAC_MDIO_C22P` to mark a port as Clause 22 or Clause 45 and build the hardware address. `stmmac_xgmac2_mdio_read()` and `stmmac_xgmac2_mdio_write()` wait on the XGMAC busy bit in the data register, write the address/data registers, wait for completion, and return read data or error status. Older XGMAC cores reject Clause 22 PHY addresses above `MII_XGMAC_MAX_C22ADDR`.

`stmmac_mdio_reset()` optionally toggles the `snps,reset` GPIO using firmware-provided `snps,reset-delays-us` delays. For non-GMAC4 platform builds it also writes a dummy MDIO address value to provide an MDC clock edge for PHYs that need one to complete reset.

`stmmac_pcs_setup()` runs after MDIO bus registration. It first allows a platform `pcs_init` callback, otherwise tries a firmware `pcs-handle`, otherwise creates an XPCS from the first bit in `mdio_bus_data->pcs_mask`. Created XPCS instances are configured with the platform 100 ns multiplier and stored in `priv->hw->xpcs`. `stmmac_pcs_clean()` calls platform `pcs_exit` and destroys any XPCS object.

`stmmac_mdio_register()` returns immediately if no MDIO bus data is present. Otherwise it computes the bus clock config, allocates an `mii_bus`, copies platform IRQs, assigns callbacks based on core type, installs an optional reset callback, sets bus ID/parent/masks, and registers the bus with `of_mdiobus_register()`. After registration it handles XGMAC dummy C45 read, skips scanning for fixed-link or explicit PHY/MDIO firmware nodes, otherwise finds the first PHY, applies a probed IRQ if supplied, records a detected PHY address if the platform did not specify one, and stores the bus in `priv->mii`.

`stmmac_mdio_unregister()` reverses bus registration by unregistering, clearing `priv`, freeing the bus, and clearing `priv->mii`. The lock helpers take and release `priv->mii->mdio_lock` when a bus exists.

## Dependencies

- Linux MDIO/PHY APIs: `mdiobus_alloc()`, `of_mdiobus_register()`, `mdiobus_unregister()`, `mdiobus_free()`, `phy_find_first()`, `phy_attached_info()`, and `struct mii_bus` Clause 22/45 callbacks.
- Firmware and GPIO APIs: `dev_fwnode()`, `fwnode_property_present()`, `fwnode_find_reference()`, `fwnode_get_named_child_node()`, `device_property_read_u32_array()`, and optional `snps,reset` GPIO handling.
- Runtime PM and MMIO APIs: `pm_runtime_resume_and_get()`, `pm_runtime_put()`, `readl()`, `writel()`, and `readl_poll_timeout()`.
- STMMAC internal definitions from `stmmac.h` and XGMAC register definitions from `dwxgmac2.h`.
- XPCS/PCS support through helpers such as `xpcs_create_fwnode()`, `xpcs_create_mdiodev()`, `xpcs_config_eee_mult_fact()`, and `xpcs_destroy()`.
- Platform data from `struct plat_stmmacenet_data` and `struct stmmac_mdio_bus_data`, including core type, bus ID, PHY address, MDIO node, PCS mask, PHY mask, clock CSR setting, and platform PCS callbacks.

## Integration Points

- `stmmac_main.c` calls `stmmac_mdio_register()` during probe before PCS and phylink setup, and calls `stmmac_mdio_unregister()` during probe failure and remove.
- `stmmac_main.c` calls `stmmac_pcs_setup()` after MDIO registration and before `stmmac_phylink_setup()`, making XPCS/PCS state available to phylink MAC callbacks.
- `stmmac_main.c` calls `stmmac_pcs_clean()` during error unwinding and remove.
- Resume logic in `stmmac_main.c` may call `stmmac_mdio_reset(priv->mii)` when resuming without WoL.
- Phylink and phylib reach the read/write callbacks through the registered `mii_bus`; PHY discovery and autonegotiation depend on these callbacks returning correct Clause 22/45 data.
- Platform firmware properties and platform data decide whether the driver scans a bus, uses a fixed link, attaches to an explicit PHY node, or creates XPCS from a PCS handle/mask.

## Risks

- Busy-bit handling differs by core family: GMAC waits on the MII address register, while XGMAC waits on the MII data register. Using the wrong path or mask would produce timeouts or corrupted MDIO transactions.
- Runtime PM balance is essential. Every successful resume in read/write paths must reach `pm_runtime_put()`, including timeout/error paths.
- Older XGMAC cores only support Clause 22 PHY addresses 0 through 3. Ignoring that limit can probe unsupported addresses or program reserved bits in `XGMAC_MDIO_C22P`.
- Clause 45 access packs register address and device address differently for GMAC4 and XGMAC. Errors here are subtle because bus registration may succeed while PHY feature discovery fails later.
- `stmmac_mdio_register()` treats `-ENODEV` from `of_mdiobus_register()` as a disabled MDIO bus and returns success with no `priv->mii`; later code must tolerate absent MDIO.
- PHY discovery is skipped when fixed-link, explicit PHY node, or MDIO firmware node exists. Changes to that branching can break device-tree-described systems.
- Reset GPIO delays are read in microseconds but implemented with millisecond sleeps via rounded division; this is suitable for sleepable reset sequencing but not exact short timing.
- Error unwinding must unregister/free the bus only after successful registration and avoid leaving `priv->mii` pointing at freed memory.

## Test and Build Signals

- Build coverage should include GMAC, GMAC4, XGMAC, platform MDIO reset, OF/fwnode, XPCS, runtime PM, and configurations where `CONFIG_STMMAC_PLATFORM` or `CONFIG_OF` changes reset behavior.
- Probe tests should cover no MDIO bus data, disabled MDIO bus (`of_mdiobus_register()` returning `-ENODEV`), explicit PHY node, fixed-link, scanned PHY, no PHY found, probed PHY IRQ assignment, PCS by platform callback, PCS by `pcs-handle`, and PCS by `pcs_mask`.
- MDIO transaction tests should cover Clause 22 read/write, Clause 45 read/write, timeout returns from busy polling, runtime-suspended devices, and XGMAC older-core address rejection.
- Clock divider tests should verify platform-fixed `clk_csr`, dynamically computed standard GMAC dividers, sun8i mappings, XGMAC mappings, and warning/truncation when the computed value exceeds the hardware mask.
- Power-management tests should check that MDIO reads/writes resume the device and release the PM reference, and that resume-triggered MDIO reset works when `priv->mii` exists.
- Removal/error-path tests should verify that `stmmac_mdio_unregister()` and `stmmac_pcs_clean()` can be called after partial setup without leaks, stale pointers, or double frees.
