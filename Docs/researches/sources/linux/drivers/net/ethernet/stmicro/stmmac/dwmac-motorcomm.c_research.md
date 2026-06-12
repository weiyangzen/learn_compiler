# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-motorcomm.c

## Purpose
This PCI glue driver supports Motorcomm YT6801-class DWMAC Ethernet controllers. It maps the PCI BAR, resets the device, reads the MAC address from eFuse patch records, configures management/OOB/interrupt moderation registers, sets up MSI-X or MSI interrupts, and then exposes the embedded GMAC4 block to stmmac.

## Important APIs/data structures
`struct dwmac_motorcomm_priv` stores the mapped BAR base. `struct motorcomm_efuse_patch` describes little-endian eFuse patch entries. Important helpers are `motorcomm_efuse_read_byte()`, `motorcomm_efuse_get_patch_value()`, `motorcomm_efuse_read_mac()`, `motorcomm_reset()`, `motorcomm_init()`, `motorcomm_resume()`, `motorcomm_default_plat_data()`, and `motorcomm_setup_irq()`.

## Control flow
`motorcomm_probe()` allocates private and stmmac platform state, enables the PCI device, maps BAR0, enables bus mastering, disables PCIe L1 ASPM as a hardware workaround, toggles system reset, waits for eFuse load, reads or generates a MAC address, allocates MSI-X or MSI, initializes management/OOB registers, sets the stmmac MMIO address to `base + GMAC_OFFSET`, and calls `stmmac_dvr_probe()`. Resume first runs the stmmac PCI resume path, then deasserts MDIO/PHY reset and reapplies Motorcomm init.

## Dependencies
The file depends on PCI managed resource APIs, MMIO polling, stmmac PCI helpers, DWMAC4/DMA definitions, and Ethernet address helpers. It binds to PCI vendor `0x1f0a` device `0x6801`.

## Integration points
The default platform data sets GMII mode, GMAC4 core, DMA/AXI settings, checksum offload, TSO, LPI clock capability, CSR clock range, and PCI suspend/resume callbacks. IRQ vectors are written into `struct stmmac_resources`, with multi-MSI enabled when MSI-X succeeds.

## Risks
MAC address discovery depends on eFuse patch records and a post-reset delay; missing records fall back to a random address. MSI-X delivery is known to fail on some cards with ASPM L1, so the driver disables L1 unconditionally. OOB WoL must be disabled during normal operation or DMA interrupts may not reach the host. eFuse polling and patch parsing are controller-specific and can fail probe.

## Test/build signals
Build requires PCI, stmmac PCI support, IO polling, and DWMAC4 support. Runtime validation should cover MSI-X and MSI fallback, random-MAC fallback, resume from D3hot, eFuse read timeout, ASPM disable warnings, and basic GMII link operation.
