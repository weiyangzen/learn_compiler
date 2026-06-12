# Research: sources/linux/drivers/pmdomain/xilinx/zynqmp-pm-domains.c

## Purpose
This driver publishes ZynqMP firmware-controlled PM nodes as generic PM domains. It requests/releases firmware nodes and updates firmware requirements as devices attach, detach, power on, and power off.

## Important APIs/data structures
- `ZYNQMP_NUM_DOMAINS` reserves 100 domain slots.
- `struct zynqmp_pm_domain` wraps `generic_pm_domain`, firmware `node_id`, and a `requested` flag.
- `zynqmp_gpd_power_on()` sets access capability and maximum QoS with `zynqmp_pm_set_requirement()`.
- `zynqmp_gpd_power_off()` sets minimum capability or wakeup capability based on attached devices' wakeup paths.
- `zynqmp_gpd_attach_dev()` requests the firmware node on first attach; `zynqmp_gpd_detach_dev()` releases it on last detach.
- `zynqmp_gpd_xlate()` lazily assigns firmware node IDs to domain slots based on the OF argument.

## Control flow
Probe allocates 100 domain wrappers and 100 genpd pointers, initializes each domain with a generated name and callbacks, marks them initially powered off, and registers a onecell provider on the parent firmware node. The xlate callback first searches existing `node_id` assignments, then fills the first empty slot for a new node ID. Attach requests the node only for the first device on a domain; detach releases it after the last device. Power-off scans the domain's device list and child hierarchy to keep wakeup capability when any device may wake the system.

## Dependencies
The file depends on the platform bus, OF platform infrastructure, generic PM domains, and ZynqMP firmware API functions such as `zynqmp_pm_request_node()`, `zynqmp_pm_release_node()`, and `zynqmp_pm_set_requirement()`. It assumes the platform device is a child of a firmware node, normally compatible with `xlnx,zynqmp-firmware`.

## Integration points
The module registers as platform alias `zynqmp_power_controller`. It registers the genpd provider on `dev->parent->of_node`, allowing firmware-node consumers to use power-domain arguments that are firmware PM node IDs. Wakeup behavior integrates with the Linux device wakeup model.

## Risks
`zynqmp_gpd_xlate()` indexes the domain array before fully validating `args_count`, so malformed callers rely on the genpd core's normal binding validation. Domain slots are lazily assigned and limited to 100; more unique node IDs return `-ENOENT`. Domain names allocated by `kasprintf()` are not freed in remove. The global `min_capability` changes behavior depending on parent firmware compatibility and may affect all instances.

## Test/build signals
Build requires `CONFIG_ZYNQMP_PM_DOMAINS`. Runtime signals include provider registration on the firmware node, successful node request/release during device bind/unbind, correct wakeup-capability retention during suspend, and firmware errors logged from requirement updates.
