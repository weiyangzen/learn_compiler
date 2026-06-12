# Research: sources/linux/drivers/pmdomain/apple/pmgr-pwrstate.c

## Purpose
`pmgr-pwrstate.c` provides generic PM-domain and reset-controller support for Apple SoC PMGR power-state registers.

## Important APIs/Data Structures
`struct apple_pmgr_ps` owns the device, one `generic_pm_domain`, one reset controller, PMGR regmap, register offset, and optional minimum state. Register bitfields define target/actual power states, auto-enable, reset, device-disable, flags, and parent-off status.

## Control Flow
Probe obtains the parent syscon regmap, reads `label` and `reg`, sets optional `apple,min-state`, detects whether the domain is active, powers on `apple,always-on` domains if needed, enables auto-PM for active domains, initializes genpd, registers an OF genpd provider, adds parent-domain subdomain links from `power-domains`, removes the platform device from regular PM participation, and registers a one-reset reset controller. Power-on/off writes the target state and polls until actual state matches. Reset assert disables the device and sets reset under genpd spinlock; deassert clears reset and disable; reset performs assert, a short delay, and deassert.

## Dependencies
The driver depends on OF, platform devices, syscon/regmap, generic PM domains, reset-controller APIs, field macros, atomic regmap polling, and Apple PMGR device-tree bindings.

## Integration Points
Each PMGR child node can provide a power domain and reset line to consumers. Parent `power-domains` properties become genpd hierarchy links. Device-tree properties `label`, `reg`, `apple,min-state`, and `apple,always-on` control registration behavior.

## Risks
Power-state writes are register ABI sensitive; clearing PMGR flags and target bits incorrectly can disturb hardware. Reset operations require the domain to be powered and clocked, and the driver only logs if reset is asserted/deasserted while off. Provider cleanup on subdomain or reset registration failure must remove genpd state. The driver assumes zero reset cells and exactly one reset per PMGR node.

## Test/Build Signals
Build with `CONFIG_APPLE_PMGR_PWRSTATE`. Runtime tests should verify power on/off polling, auto-enable behavior for active domains, always-on correction, min-state programming, reset assert/deassert/status, parent subdomain links, and error handling for missing `label` or `reg` properties.
