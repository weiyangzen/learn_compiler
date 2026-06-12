# Research: sources/linux/drivers/usb/dwc3/dwc3-st.c

## Purpose
`dwc3-st.c` is the STMicroelectronics STi DWC3 glue driver. It controls glue clocks/resets, routes UTMI VBUS signals, programs static host/peripheral mode through syscfg, populates the DWC3 child, and restores wrapper state across system sleep.

## Important APIs/data structures
`struct st_dwc3` stores the device, glue MMIO base, syscfg regmap and offset, static `dr_mode`, and powerdown/softreset controls. `st_dwc3_drd_init()` writes static host or peripheral configuration to syscfg. `st_dwc3_init()` programs glue reset/clock bits, xHCI revision, VBUS signal muxing, and PIPEW reset release.

## Control flow
Probe maps the named `reg-glue` resource, obtains the `st,syscfg` regmap and `syscfg-reg` offset, finds the `snps,dwc3` child, deasserts powerdown and softreset controls, populates the child, finds the child platform device to read its `dr_mode`, programs static DRD syscfg mode, initializes glue registers, and stores driver data. Remove depopulates children and asserts resets. Suspend asserts both resets and selects pinctrl sleep state; resume selects default pinctrl, deasserts resets, reruns static mode programming, and reinitializes glue.

## Dependencies
Depends on OF platform population, syscon/regmap, named MMIO resources, reset controls, pinctrl PM helpers, USB `dr_mode` parsing, and DWC3 child platform devices.

## Integration points
The compatible string is `st,stih407-dwc3`. The wrapper discovers the child `snps,dwc3` device to align wrapper host/device bits with the child's configured mode.

## Risks
Only static host and peripheral modes are supported; OTG/dual-role defaults fail with `-EINVAL`. Probe depends on named resources and syscfg phandles being correct. Reset assertions on suspend remove wrapper state, so resume must rerun both syscfg and glue initialization. Child lookup after populate requires the child driver/device to exist.

## Test/build signals
Build requires regmap/syscon, reset, pinctrl, OF, and USB mode helpers. Runtime signals include successful syscfg lookup, child creation, correct host/peripheral syscfg bits, VBUS mux behavior, reset sequencing, and restore after suspend/resume.
