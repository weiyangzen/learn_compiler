# Research: sources/linux/drivers/bus/stm32_firewall.c

## Purpose

This file is the common STM32 firewall framework shared by controller drivers and consumers. It parses `access-controllers` phandles, tracks registered firewall controllers, grants or releases access through controller callbacks, and pre-filters child bus nodes so forbidden devices are never probed.

## Important APIs/Data Structures

- The framework centers on `struct stm32_firewall` and `struct stm32_firewall_controller` from the public headers it includes.
- `stm32_firewall_get_firewall()` parses a node’s `access-controllers` list, resolves each phandle to a registered controller, extracts the first argument as the firewall ID, and stores any remaining arguments as controller-specific extra data.
- Access helpers `stm32_firewall_grant_access()`, `stm32_firewall_grant_access_by_id()`, `stm32_firewall_release_access()`, and `stm32_firewall_release_access_by_id()` forward to the selected controller callbacks.
- `stm32_firewall_get_grant_all_access()` is a consumer convenience wrapper that allocates all firewall descriptors for a device and grants them in sequence.
- `stm32_firewall_controller_register()`, `stm32_firewall_controller_unregister()`, and `stm32_firewall_populate_bus()` form the controller-facing API.

## Control Flow

- Controller drivers call `stm32_firewall_controller_register()` to add themselves to the global `firewall_controller_list` under mutex protection.
- Consumers or bus-population code later call `stm32_firewall_get_firewall()` or `stm32_firewall_get_grant_all_access()` to parse the relevant phandle references and resolve them to the registered controllers.
- `stm32_firewall_grant_access*()` validates inputs, looks up the stored controller, and dispatches to the controller-specific `grant_access` callback.
- `stm32_firewall_populate_bus()` iterates each available child of a firewall bus. It requires every child to carry `access-controllers`, allocates a temporary array of parsed firewall descriptors, and asks each referenced controller whether access is allowed.
- If access to a child is denied, the framework detaches that child node with `of_detach_node()` so the platform bus will not probe it.

## Dependencies

- Device tree phandle iteration and argument parsing APIs.
- A global list and mutex from the kernel list/locking infrastructure.
- Public STM32 firewall headers defining controller and client-facing data structures.

## Integration Points

- ETZPC, RIFSC, and the OP-TEE debug bus register themselves here as firewall controllers.
- Any downstream STM32 device using `access-controllers` phandles is parsed through this framework before or during probe.
- Bus-controller drivers call `stm32_firewall_populate_bus()` to detach forbidden children before `of_platform_populate()`.

## Risks

- Child denial is implemented by detaching nodes from the device tree, which is effective but invasive; repeated or out-of-order callers could complicate later introspection.
- The framework trusts controller callbacks for policy enforcement and does not add controller-type-specific validation beyond controller existence.
- Parsing logic assumes the first phandle argument is always the firewall ID and all others are controller-specific extra args; binding drift would corrupt the interpretation.

## Test/Build Signals

- Build signal: multiple exported GPL symbols make this file a shared dependency for STM32 bus/firewall drivers.
- Integration signal: registering a controller should allow later phandle resolution by `stm32_firewall_get_firewall()`.
- Access-control signal: denied children should be detached and never reach normal platform-driver probe.
- Error signal: missing controllers, malformed phandles, or absent `access-controllers` properties are surfaced as explicit negative errno paths.
