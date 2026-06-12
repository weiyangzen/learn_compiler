# Research: sources/linux/drivers/phy/broadcom/phy-bcm-sr-pcie.c

## Purpose
This driver exposes Broadcom Stingray PCIe PHYs and validates whether each requested core is enabled as a root complex by the PIPEMUX strap. It also handles the special PAXC PHY power-status check.

## Important APIs/Data Structures
`struct sr_pcie_phy_core` stores the PCIe SS base, CDRU and MHB syscon regmaps, decoded `pipemux`, and nine PHY entries. `struct sr_pcie_phy` stores core pointer, index, and PHY handle. `pipemux_table[]` maps strap values to root-complex core bitmaps. Separate PHY ops exist for normal PCIe cores and PAXC.

## Control Flow
Probe maps the base resource, looks up `brcm,sr-cdru` and `brcm,sr-mhb`, reads the PIPEMUX setting from config or strap, validates it, creates nine PHYs, and registers a custom xlate. Xlate returns a PHY by phandle argument index. Normal PHY init checks `pipemux_table` and returns `-ENODEV` for cores not enabled as root complex. PAXC init verifies the requested index is the final PHY and checks MHB power status bits.

## Dependencies
The driver depends on generic PHY, MFD syscon/regmap, platform MMIO, OF, and direct `readl`.

## Integration Points
The compatible string is `brcm,sr-pcie-phy`. PCIe host controller nodes pass a PHY index and use init success/failure to decide whether a given core should enumerate.

## Risks
PIPEMUX table correctness is central; unsupported strap values fail probe. Non-root-complex cores intentionally return `-ENODEV`, which consumers must tolerate. PAXC depends on MHB power state being established before init.

## Test/Build Signals
Runtime signals include valid PIPEMUX decode, correct PHY index xlate, PCIe host enumeration only for enabled RC cores, and no PAXC power-status error.
