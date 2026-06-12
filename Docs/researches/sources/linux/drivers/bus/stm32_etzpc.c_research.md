# Research: sources/linux/drivers/bus/stm32_etzpc.c

## Purpose

This file implements the STM32 ETZPC firewall controller driver. It validates whether a peripheral or memory target is configured as non-secure and assigned to the Cortex-A7, registers itself with the shared STM32 firewall core, and populates only the child nodes that pass that access policy.

## Important APIs/Data Structures

- `stm32_etzpc_grant_access()` is the core policy callback. It checks the ETZPC decode-protection registers for a given firewall ID and returns access only when the protection value equals `ETZPC_PROT_A7NS`.
- `stm32_etzpc_release_access()` is a mandatory no-op callback for the firewall framework.
- `stm32_etzpc_probe()` allocates a `struct stm32_firewall_controller`, maps registers, derives `max_entries` from the hardware configuration register, registers the controller, asks the common firewall layer to pre-screen children, and then populates them.
- Register definitions such as `ETZPC_DECPROT`, `ETZPC_HWCFGR`, and the `FIELD_GET()` masks encode the hardware layout.

## Control Flow

- Probe allocates the controller, maps the first resource with `devm_platform_get_and_ioremap_resource()`, and fills out the firewall-controller fields.
- It reads `ETZPC_HWCFGR` to determine the number of peripheral-secure and AHB-secure entries and sets `max_entries` to their sum.
- The driver then registers the controller via `stm32_firewall_controller_register()`.
- `stm32_firewall_populate_bus()` scans child nodes and detaches nodes that this controller will not grant access to.
- Finally, `of_platform_populate()` instantiates the remaining allowed children beneath the ETZPC bus.
- When a client asks for access, `stm32_etzpc_grant_access()` calculates which `DECPROT` register contains the ID and verifies the 2-bit field equals the expected non-secure Cortex-A7 setting.

## Dependencies

- STM32 firewall framework and its controller-registration helpers.
- MMIO access plus `FIELD_GET()` for hardware capability discovery.
- OF child population.

## Integration Points

- Child nodes under the ETZPC bus are filtered through the common firewall framework before probing.
- Other STM32 drivers can consume the registered controller indirectly through `access-controllers` phandles parsed by the common firewall layer.
- The controller type covers both `STM32_PERIPHERAL_FIREWALL` and `STM32_MEMORY_FIREWALL`.

## Risks

- The grant callback only checks the current ETZPC programming; it does not modify hardware, so a misconfigured secure-world or bootloader setup simply causes probe denial.
- The driver has no explicit unregister/remove path, so it assumes the simple platform-driver lifetime is sufficient.
- Child filtering happens before `of_platform_populate()`, and denied nodes are detached from the live tree, which is an aggressive but intentional integration choice.

## Test/Build Signals

- Build signal: module registration via `module_platform_driver(stm32_etzpc_driver)`.
- Runtime signal: successful probe reports no error from controller registration and child-bus population.
- Policy signal: a child node with an ETZPC entry not programmed as `A7NS` should be denied before probe.
- Debug signal: `dev_dbg()` logs in the grant callback can distinguish invalid bus configuration from generic probe failures.
