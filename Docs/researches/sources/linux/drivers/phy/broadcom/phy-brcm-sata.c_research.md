# Research: sources/linux/drivers/phy/broadcom/phy-brcm-sata.c

## Purpose
This driver provides Broadcom SATA PHY initialization for several STB, iProc, and DSL PHY generations. It handles per-port generic PHY creation, banked PHY register access, PLL/OOB setup, spread-spectrum clocking, RX adaptive equalization, and selected calibration.

## Important APIs/Data Structures
`enum brcm_sata_phy_version` selects STB 16 nm/28 nm/40 nm, iProc NS2/NSP/SR, and DSL 28 nm flows. `struct brcm_sata_phy` stores device, PHY and optional control bases, version, and up to two ports. `struct brcm_sata_port` stores port number, generic PHY, SSC enable, RXAEQ mode/value, and TX amplitude. `brcm_sata_phy_wr()` and `brcm_sata_phy_rd()` implement banked PCB register access with version-specific port spacing. PHY ops implement `.init` and `.calibrate`.

## Control Flow
Probe requires child port nodes, maps the named `phy` resource, determines version from compatible, maps `phy-ctrl` for NS2, iterates child nodes, validates `reg` port ids, creates each port PHY, reads properties such as `brcm,rxaeq-mode`, `brcm,rxaeq-value`, `brcm,tx-amplitude-millivolt`, and `brcm,enable-ssc`, then registers a simple provider. Init dispatches by version: STB variants program SSC/RXAEQ or 16 nm CDR/AEQ/TX settings; NS2 and NSP program OOB/PLL and poll PLL lock; SR programs PLL values, checks lock, flips TX polarity, and configures OOB; DSL writes PLL and AEQ setup and polls lock. Calibrate supports STB 28 nm/40 nm by setting RX frequency monitor correction.

## Dependencies
The driver depends on generic PHY, platform named resources, OF child nodes/properties, direct MMIO access, delays, and kernel bit helpers.

## Integration Points
Compatible strings include `brcm,bcm7216-sata-phy`, `brcm,bcm7445-sata-phy`, `brcm,bcm7425-sata-phy`, `brcm,iproc-ns2-sata-phy`, `brcm,iproc-nsp-sata-phy`, `brcm,iproc-sr-sata-phy`, and `brcm,bcm63138-sata-phy`. AHCI/SATA controllers consume child PHYs by port phandles.

## Risks
Initialization is highly variant-specific and uses many characterized magic values. PLL lock polling failures return `-ETIMEDOUT` and block port use. Child DT mistakes in `reg` or tuning properties can select invalid ports or out-of-range RXAEQ values. Banked register access depends on correct spacing for 40 nm versus 28 nm-style layouts.

## Test/Build Signals
Runtime signals include successful per-port registration, PLL lock on each active port, link establishment with SATA devices, correct SSC/RXAEQ behavior from DT properties, and successful `.calibrate` only on supported STB variants.
