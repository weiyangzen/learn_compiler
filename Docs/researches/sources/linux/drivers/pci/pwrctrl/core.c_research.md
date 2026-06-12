# Research: sources/linux/drivers/pci/pwrctrl/core.c

## Purpose

This file implements the shared PCI power-control framework. It lets platform pwrctrl devices be created from PCI-related devicetree nodes, coordinates provider readiness with PCI device enumeration, recursively powers pwrctrl devices on or off, and destroys the platform devices when no longer needed.

## Important APIs and Data Structures

- `struct pci_pwrctrl` is the provider context stored as driver data and expected to carry `dev`, notifier state, and `power_on`/`power_off` callbacks.
- `pci_pwrctrl_init()` initializes a provider context and stores it on the platform device.
- `pci_pwrctrl_device_set_ready()` registers a PCI bus notifier; `devm_pci_pwrctrl_device_set_ready()` adds managed cleanup.
- `pci_pwrctrl_power_on_devices()` and `pci_pwrctrl_power_off_devices()` recursively invoke provider callbacks below a host controller node.
- `pci_pwrctrl_create_devices()` and `pci_pwrctrl_destroy_devices()` create and remove OF-backed platform devices for nodes that need power control.

## Control Flow

Provider probes call `pci_pwrctrl_init()`, assign callbacks, and call the managed ready helper. The ready helper registers a notifier on `pci_bus_type`. When a PCI device with the same firmware node as a pwrctrl platform device is added, `pci_pwrctrl_notify()` marks the PCI device's OF node as reused so pin setup is not duplicated across the two device objects.

Creation walks the host controller's available child nodes depth-first. A platform device is skipped if one already exists or if `pci_pwrctrl_is_required()` rejects the node. A node is required only when it has a `compatible` string beginning with `pci` and either local PCI supplies or graph-connected remote endpoint supplies. Power-on also walks depth-first, requires the provider driver to be bound, and returns `-EPROBE_DEFER` if not. On a power-on error, already processed siblings are powered off. Destruction and power-off recurse through children before acting on the current node.

## Dependencies

The framework depends on the platform bus, PCI bus notifier infrastructure, OF graph helpers, OF platform-device creation, firmware-node comparison, device properties, and exported `linux/pci-pwrctrl.h` declarations. It also uses `of_pci_supply_present()` from PCI internals via `../pci.h`.

## Integration Points

Host controller code can call `pci_pwrctrl_create_devices()` before enumeration, `pci_pwrctrl_power_on_devices()` before scanning, and `pci_pwrctrl_power_off_devices()` or `pci_pwrctrl_destroy_devices()` during cleanup. Provider drivers in this directory plug in through `struct pci_pwrctrl` callbacks. The notifier integrates pwrctrl-created platform devices with later PCI device creation using the same devicetree node.

## Risks

Power-on currently uses probe deferral instead of a blocking wait when a provider is not bound, which can delay enumeration and requires callers to handle `-EPROBE_DEFER`. Recursive traversal assumes the devicetree hierarchy accurately represents PCI power dependencies. The notifier compares firmware nodes exactly; mismatches prevent OF node reuse marking. On partial power-on failure, only earlier siblings before the failing child are unwound at the parent level, so callback idempotency remains important.

## Test and Build Signals

Build signals require `CONFIG_PCI_PWRCTRL` and OF support used by the code paths. Runtime signals include debug messages for skipped OF nodes, probe deferrals when provider drivers are not bound, and provider-specific power-on/off logs. Tests should cover node requirement filtering, existing platform-device skip behavior, notifier reuse marking, recursive creation/destruction, depth-first power sequencing, and rollback after provider callback failures.
