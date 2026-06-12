# Research: sources/linux/drivers/net/phy/broadcom.c

## Purpose

This is the main Broadcom PHY driver for many BCM54xx Gigabit PHYs, BCM5481x/54811 BroadR-Reach variants, BCM54616S SerDes modes, Fast Ethernet PHYs, and internal switch PHY IDs. It handles common initialization, clock delay and refclock behavior, PHY DSP workarounds, interrupts, suspend/resume, wake-on-LAN, stats, LEDs, PTP integration, and BroadR-Reach status handling.

## Important APIs/Data Structures

- `struct bcm54xx_phy_priv` stores stats, optional Broadcom PTP state, wake IRQ state, and BroadR-Reach mode.
- `bcm54811_linkmodes[]` and `lds_br_bits[]` define mode sets for BCM54811 IEEE versus BroadR-Reach operation.
- Common init helpers include `bcm54xx_config_init()`, `bcm54xx_config_clock_delay()`, `bcm54xx_adjust_rxrefclk()`, and `bcm54xx_phydsp_config()`.
- BroadR-Reach helpers include `bcm5481x_set_brrmode()`, `bcm5481x_read_abilities()`, `bcm54811_config_aneg()`, and `bcm54811_lre_read_status()`.
- `broadcom_drivers[]` is the large phylib registration table for BCM5411, BCM5421, BCM54210E, BCM546x, BCM548x, BCM50610, BCM57780, BCM5221/FET, and switch-internal PHYs.

## Control Flow

- Probe allocates private state and stats, attempts `bcm_ptp_probe()`, optionally requests a wake GPIO IRQ, and marks the MDIO device wake-capable when either PHY IRQ or wake IRQ exists.
- Common config masks interrupts globally, unmasks link/speed/duplex events, applies model-specific setup, runs DSP workarounds, configures LED behavior for non-SFP setups, initializes PTP, and acknowledges pending WoL status.
- Suspend snapshots stats, stops PTP, acknowledges WoL status, either enables wake IRQ for WoL or powers down the PHY and optionally enters IDDQ.
- Resume disables wake IRQ if needed, exits IDDQ, resumes the generic PHY, waits for internal reset release, optionally soft-resets, and reruns common initialization.
- BCM54811 BroadR-Reach mode is selected by device-tree `brr-mode`, changes supported link modes, disables LDS where required, and reads link status from LRE registers rather than generic BMSR.
- FET PHYs use separate init, interrupt, suspend, and BCM5221 MDIX control/status paths.

## Dependencies

- Shared Broadcom helpers from `bcm-phy-lib.h` for shadow/expansion registers, stats, interrupts, LEDs, WoL, cable-related utilities, and LRE autoneg.
- Exported PTP helper functions from `bcm-phy-ptp.c`.
- Linux phylib, device tree, GPIO descriptor, IRQ wake, PM wakeup, and module infrastructure.
- Broadcom IDs, flags, and register definitions from `<linux/brcmphy.h>`.

## Integration Points

- phylib binds all registered model IDs through `module_phy_driver()` and the MDIO table.
- ethtool integrates through stats, WoL, LED brightness, autonomous EEE disable, and BroadR-Reach-aware feature reporting.
- MAC and board configuration interact via `phydev->interface`, `dev_flags`, wake GPIO, SFP detection, and device-tree properties such as `brr-mode` and `enet-phy-lane-swap`.
- PTP support is attached by setting `phydev->mii_ts` in the PTP helper when supported.

## Risks

- Many model-specific branches share one common init path; adding a quirk without narrowing by model or flags can affect unrelated PHYs.
- Clock delay and refclock control depend on interface mode and `dev_flags`; mistakes can break RGMII timing or CLK125 behavior.
- Suspend avoids read/modify/write for power-down because it can leave LEDs active; generic cleanup could regress low-power behavior.
- BroadR-Reach mode changes autoneg, supported modes, master/slave status, and status registers, so generic phylib assumptions do not always hold.
- PTP probing failure is propagated from `bcm54xx_phy_probe()`, making timestamp helper regressions capable of preventing affected PHYs from probing.

## Test/Build Signals

- Build signal: the file should compile with Broadcom PTP symbols and all PHY IDs available from `brcmphy.h`.
- Runtime signal: representative BCM54xx and FET PHYs should probe, expose stats, configure LEDs, and report link changes through shared interrupts.
- Power signal: WoL-enabled suspend should keep wake capability active; non-WoL suspend should power down and resume by rerunning init.
- BroadR-Reach signal: BCM54811 with and without `brr-mode` should expose different supported modes and status paths.
