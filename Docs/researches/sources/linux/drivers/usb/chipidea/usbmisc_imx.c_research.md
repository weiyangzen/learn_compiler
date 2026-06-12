# Research: sources/linux/drivers/usb/chipidea/usbmisc_imx.c

## Purpose
This file implements the NXP/Freescale i.MX and S32G USB miscellaneous register driver used by ChipIdea-based USB controllers. It hides SoC-specific non-core register programming behind exported helper functions for initialization, wakeup, HSIC, charger detection, pullup handling, suspend/resume, and power-loss recovery.

## Important APIs/Data Structures
- `struct usbmisc_ops` is the per-SoC callback table with hooks for `init`, `post`, `set_wakeup`, HSIC connect/clock control, charger detection, power-loss check, pullup, and VBUS comparator control.
- `struct imx_usbmisc` stores the MMIO base, optional block-control MMIO base, spinlock, and selected ops table.
- Exported helpers include `imx_usbmisc_init()`, `imx_usbmisc_init_post()`, `imx_usbmisc_hsic_set_connect()`, `imx_usbmisc_charger_detection()`, `imx_usbmisc_pullup()`, `imx_usbmisc_suspend()`, and `imx_usbmisc_resume()`.
- Per-family ops tables cover i.MX25/35, i.MX27, i.MX51/53, i.MX6Q/SX/UL, VF610, i.MX7D/7ULP/8ULP, i.MX94/95, and S32G2/G3.
- `usbmisc_imx_dt_ids[]` maps compatible strings to the correct ops table.
- Register macros describe SoC-specific bits for overcurrent polarity/disable, power polarity, wakeup sources, HSIC, ULPI, charger detection, PHY tuning, block-control wakeup, and S32G errata.

## Control Flow
The platform driver's `usbmisc_imx_probe()` allocates `struct imx_usbmisc`, maps the primary register resource, optionally maps a second block-control resource, selects the ops table from device-tree match data, and stores driver data.

The main ChipIdea platform code calls exported helpers with `struct imx_usbmisc_data`. Each helper checks for missing data and optional callbacks, then dispatches to the SoC-specific implementation. Init callbacks program register fields such as overcurrent behavior, power polarity, non-burst mode, HSIC clocks, ULPI clock selection, wakeup source selection, and PHY tuning. Post-init callbacks handle late VBUS divider and wakeup disable setup.

Suspend first disables the VBUS comparator if supported, enables wakeup if requested, and turns off HSIC clocks for HSIC controllers. Resume checks for power loss and reinitializes if needed, disables wakeup if it had been enabled, restores HSIC clocks, and re-enables the VBUS comparator.

Charger detection on i.MX7-style hardware validates VBUS, forces non-driving mode, performs data-contact detection, primary detection, optional secondary detection, updates `usb_phy->chg_state` and `chg_type`, and disables charger-detection circuitry afterward.

## Dependencies
- The public `struct imx_usbmisc_data` and related declarations come from `ci_hdrc_imx.h`.
- Uses platform device, device tree, MMIO mapping, spinlocks, delays, and module/platform-driver infrastructure.
- Integrates with USB role-mode values, USB PHY charger state/type fields, and ChipIdea platform code that calls the exported helpers.

## Integration Points
- Acts as the non-core register companion to the i.MX ChipIdea glue driver.
- Device tree compatible strings select hardware-specific behavior without changing callers.
- Exported symbols are used by the i.MX ChipIdea controller code during probe, post-probe, suspend/resume, HSIC setup, pullup changes, and charger detection.
- i.MX95/i.MX94 can use an optional second MMIO region for HSIO block-control wakeup bits.

## Risks
- Register layouts differ heavily by SoC; using the wrong compatible string can program unrelated bits.
- Many paths are read-modify-write sequences protected by a spinlock, but register defaults may also be influenced by bootloader state.
- Wakeup-source decisions depend on `ext_id`, `ext_vbus`, and `available_role`; incorrect platform data can break wake from suspend.
- Charger detection uses timing-sensitive BC 1.2 sequences and directly updates USB PHY charger state.
- Power-loss checks compare against reset values; false positives cause reinit, while false negatives may leave stale register state.
- i.MX95 warns but continues if the block-control resource is missing, reducing wakeup programming coverage.

## Test/Build Signals
- Build coverage should include `CONFIG_USB_CHIPIDEA_IMX` style configurations across OF/platform-driver builds.
- Device-tree coverage should bind each listed compatible to the expected ops table.
- Runtime signals include correct overcurrent/power polarity behavior, successful HSIC clock/connect sequencing, suspend/resume wake functionality, charger type detection on supported SoCs, and recovery after simulated USB power loss.
