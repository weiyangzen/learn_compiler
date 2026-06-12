# Research: sources/linux/drivers/phy/renesas/phy-rcar-gen3-usb2.c

## Purpose

This driver exposes the Renesas R-Car Gen3 and related RZ USB2 PHY block through the generic PHY framework. It supports multiple logical PHY users for one hardware channel, OTG role detection and role switching, optional VBUS regulator control, reset handling, runtime PM, and board variants selected by device-tree compatible strings.

## Important APIs/Data Structures

The driver registers `rcar_gen3_phy_usb2_driver` as a platform driver and provides PHYs through `devm_of_phy_provider_register()` with `rcar_gen3_phy_usb2_xlate()`. Its main PHY operation table is `rcar_gen3_phy_usb2_ops`, with `init`, `exit`, `power_on`, and `power_off`; `rz_g1c_phy_usb2_ops` omits power callbacks for that variant.

`struct rcar_gen3_chan` owns the mapped USB2 register base, device pointer, variant data, extcon, reset control, four `struct rcar_gen3_phy` instances, optional VBUS regulator, work item, spinlock, detected `dr_mode`, and OTG flags. `struct rcar_gen3_phy` tracks the generic PHY object, interrupt-enable bits, and initialized/powered state. `struct rcar_gen3_phy_drv_data` selects variant behavior such as absent ADP control, bus initialization, UTMI register setup, VBUS-level control, and OB interrupt masks.

The driver also implements a local regulator named `otg-vbus-regulator` through `rcar_gen3_phy_usb2_regulator_ops` when a child `vbus-regulator` node is present.

## Control Flow

Probe maps the MMIO resource, derives a unified dual-role mode by checking all PHY phandles, optionally allocates/registers extcon, deasserts reset, enables runtime PM, selects variant data, initializes the RZ/G3S AHB bus setting when required, creates four PHY objects, selects an optional mux state, obtains or registers VBUS control, requests an optional OTG IRQ, registers the PHY provider, and creates the `role` sysfs attribute for OTG channels.

`rcar_gen3_phy_usb2_init()` enables the relevant controller interrupt bits, programs speed/resume and over-current timing once per channel, initializes OTG detection when host-controller PHYs are initialized, releases SIDDQ on VBUS-level variants, and performs RZ/V2H UTMI setup. `exit()` removes the PHY's interrupt bits and disables common UCOM interrupt only after all logical PHYs are inactive.

`power_on()` enables the external VBUS regulator if applicable and toggles `USB2_USBCTR_PLL_RST` only for the first powered logical PHY. `power_off()` marks the logical PHY off, resets PLL when all logical PHYs are off, and disables VBUS if this driver enabled it.

OTG state is driven by `rcar_gen3_phy_usb2_irq()`, `rcar_gen3_check_id()`, `rcar_gen3_device_recognition()`, and role helpers that program `USB2_COMMCTRL`, `USB2_LINECTRL1`, and VBUS bits. Extcon updates are deferred to `rcar_gen3_phy_usb2_work()`.

## Dependencies

The file depends on generic PHY, platform device, OF, runtime PM, reset, regulator, extcon, workqueue, spinlock, optional mux consumer, USB OF helpers, and direct MMIO access. It relies on compatible-specific register semantics for R-Car Gen3, RZ/G1C, RZ/G2L, RZ/G3S, RZ/T2H, and RZ/V2H variants.

## Integration Points

Consumers obtain one of four logical PHYs via phandle argument index: combined host-controller, OHCI, EHCI, or HSUSB. USB host/device controllers observe role and charger state through extcon events and may use the `role` sysfs attribute for manual OTG role switching. Device tree provides compatible strings, optional `renesas,no-otg-pins`, `vbus` supply, optional `vbus-regulator` child, optional IRQ, resets, mux state, and controller `dr_mode` by PHY.

## Risks

The four logical PHYs share one hardware block, so incorrect initialized/powered bookkeeping can prematurely disable interrupts or reset the PLL. OTG role transitions are protected by a spinlock, but extcon state changes are deferred, so ordering with USB controller consumers matters. Variant flags are tightly coupled to register layout; using the wrong compatible can write the wrong VBUS, ADP, UTMI, or bus-control registers. `rcar_gen3_get_dr_mode()` returns unknown if PHY users disagree, disabling OTG behavior for mixed configurations. VBUS handling has multiple paths: external regulator, internal regulator, ADP control, and VBCTRL control, so board description errors can leave VBUS driven incorrectly.

## Test/Build Signals

Build coverage comes through the Renesas PHY Kconfig/Makefile outside this file and requires the generic PHY, regulator, extcon, reset, mux, and PM APIs. Runtime signals include successful probe, PHY provider registration, optional IRQ request, sysfs `role` creation for OTG channels, extcon updates for `EXTCON_USB` and `EXTCON_USB_HOST`, and absence of `dev_err_probe()` failures for VBUS/regulator/mux/reset resources. Hardware validation should exercise host-only, peripheral-only, OTG IRQ-driven role detection, manual role switching, suspend/resume reset reinitialization, and all supported compatible variants.
