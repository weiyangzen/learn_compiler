# Research: sources/linux/arch/arm/mach-omap2/omap-iommu.c

## Purpose
Adds OMAP/DRA7-specific powerdomain and emulation-clockdomain quirks around IOMMU use, so selected IOMMU devices can temporarily constrain low-power transitions.

## Important APIs/Data Structures
- `struct pwrdm_link` caches `device -> powerdomain` associations.
- `int omap_iommu_set_pwrdm_constraint(struct platform_device *pdev, bool request, u8 *pwrst)` is the public entry point.
- Helpers:
- `omap_iommu_dra7_emu_swsup_config()`
- `_get_pwrdm()`
- Global state: `iommu_lock`, `emu_clkdm`, `emu_count`.

## Control Flow
On first use, `_get_pwrdm()` resolves the device's functional clock from DT, maps it to an OMAP clockdomain, then to its powerdomain, caching the result in a small linked list. `omap_iommu_set_pwrdm_constraint()` reads the current next-power-state when `request` is true, enables a DRA7 DSP emulation clockdomain no-idle quirk if needed, and if the current target state is retention or shallower, updates the powerdomain target to `ON` during the request. On release, it restores the saved `pwrst` and drops the emulation clockdomain override once the reference count reaches zero.

## Dependencies
- Device tree clock lookup and OMAP clock internals (`to_clk_hw_omap`, `clkdm_lookup`, `clkdm_get_pwrdm`).
- OMAP powerdomain framework for `pwrdm_read_next_pwrst()` and `pwrdm_set_next_pwrst()`.
- DRA7-compatible string matching via `of_device_is_compatible()`.

## Integration Points
- Intended to be called by OMAP IOMMU users or glue code before and after activity that must prevent power collapse.
- The DRA7-specific DSP IOMMU path uses the emulation clockdomain workaround on top of normal powerdomain constraints.

## Risks
- Cache entries are never freed, which is fine for static platform devices but assumes a mostly non-hotpluggable topology.
- The code depends on parent DT clock topology and OMAP clock metadata being present; missing metadata turns into runtime `-ENODEV`.
- Shared reference counting around `emu_clkdm` must stay balanced across callers.

## Test/Build Signals
- Runtime `dev_err()` messages clearly expose missing clocks, clockdomains, or powerdomains.
- Build success depends on OMAP clock internals that are more specialized than generic Linux clock APIs.
