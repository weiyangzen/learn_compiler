# Research: sources/linux/drivers/usb/dwc3/dwc3-meson-g12a.c

## Purpose
`dwc3-meson-g12a.c` implements the Amlogic Meson USB control/glue layer for GXL, GXM, AXG, G12A, and A1 families. It configures USB2/USB3 PHY control registers, clocks, reset, VBUS regulator, dynamic OTG ID switching, and an optional userspace-controllable role switch before creating DWC2/DWC3 children.

## Important APIs/data structures
`struct dwc3_meson_g12a_drvdata` describes per-SoC clocks, PHY names, regmap layout, PHY-mode methods, and pre/post USB initialization callbacks. `struct dwc3_meson_g12a` stores regmaps, reset, PHY handles, port counts, OTG mode, current PHY mode, VBUS regulator, and `usb_role_switch` state. The main helpers are `dwc3_meson_g12a_usb_init_glue()`, `dwc3_meson_g12a_otg_mode_set()`, `dwc3_meson_g12a_irq_thread()`, `dwc3_meson_g12a_otg_init()`, and the GXL/G12A regmap and PHY-mode variants.

## Control flow
Probe maps the glue resource, selects match data, optionally gets VBUS, gets/enables SoC clocks, resets the wrapper, acquires PHYs and counts USB2/USB3 ports, creates regmaps, enables VBUS, chooses initial OTG PHY mode from `dr_mode`, programs glue registers, initializes and powers PHYs, runs post-init if required, populates child devices, registers OTG IRQ handling and role switch, then enables runtime PM. The OTG IRQ reads ID status and switches between host and device modes. Role-switch requests call the same mode setter, optionally toggling VBUS, updating PHY mode, and applying glue isolation. Suspend powers off/exits PHYs, disables VBUS in host mode, and rearms reset; resume resets hardware, reinitializes glue/PHYs, restores VBUS, and reapplies post-init.

## Dependencies
Depends on regmap MMIO, resets, clock bulk APIs, generic PHY, regulators, OF platform children, runtime PM, USB role switch, USB OTG mode helpers, and bitfield helpers.

## Integration points
Compatible match data maps each Meson family to its register and PHY policy. The wrapper publishes role-switch endpoints for the `snps,dwc3` child and optional `snps,dwc2` device. It also consumes child maximum topology indirectly through PHY names and exposes userspace role control when registered.

## Risks
The GXL/GXM path carries a documented host-port-disable workaround with a 500 ms recovery delay and warns about broken manual OTG switching. SoC data must match the DT PHY naming and clock layout; the GXL/GXM `num_clks` entries are easy to audit because clock arrays differ across families. Role changes touch regulators, PHY mode, and glue bits, so partial failure can leave inconsistent role state. Resume loops return on first PHY failure without unwinding earlier initialized PHYs.

## Test/build signals
Build requires regmap, PHY, regulator, reset, clocks, role-switch, and OF support. Runtime signals include printed USB2/USB3 port counts, successful child population, VBUS enable/disable on role changes, ID IRQ mode switching, role-switch get/set behavior, and USB enumeration after suspend/resume on both host and device paths.
