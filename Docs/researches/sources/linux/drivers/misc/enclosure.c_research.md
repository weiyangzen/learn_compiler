# Research: sources/linux/drivers/misc/enclosure.c

## Purpose

This file implements the Linux enclosure services class. It lets other kernel drivers register a storage enclosure, publish component devices under the `enclosure` class, associate real devices with slots/components, and expose component control/status attributes through sysfs callbacks.

## Important APIs/Data Structures

- `container_list` and `container_list_lock` track all registered enclosure devices globally.
- Exported APIs include `enclosure_find()`, `enclosure_for_each_device()`, `enclosure_register()`, `enclosure_unregister()`, `enclosure_component_alloc()`, `enclosure_component_register()`, `enclosure_add_device()`, and `enclosure_remove_device()`.
- `struct enclosure_device` and `struct enclosure_component` are defined in `<linux/enclosure.h>` and are allocated/managed here.
- `struct enclosure_component_callbacks` supplies provider callbacks for ID, fault, status, active, locate, and power state operations.
- `enclosure_class` defines the top-level device class and class attributes.
- Component attributes include `fault`, `status`, `active`, `locate`, `power_status`, `type`, and `slot`.

## Control Flow

- Module init registers the `enclosure` class; exit unregisters it.
- `enclosure_register()` allocates a flexible `enclosure_device`, attaches it to the parent device, initializes component defaults, registers the enclosure device, and adds it to the global list.
- `enclosure_component_alloc()` reserves a component slot, assigns type/number/name, handles duplicate component names by suffixing, and prepares class groups.
- `enclosure_component_register()` publishes the prepared component device.
- `enclosure_add_device()` associates a real kernel device with a component, replacing any existing association and creating reciprocal sysfs links.
- `enclosure_remove_device()` finds the component holding a device, removes sysfs links, drops the device reference, and clears the association.
- `enclosure_unregister()` removes the enclosure from the global list, unregisters registered components, replaces callbacks with null callbacks, and unregisters the enclosure class device.
- Sysfs show/store handlers call provider callbacks when present and format or parse component state.

## Dependencies

- Linux driver core class/device registration.
- Sysfs link and attribute APIs.
- Kernel lists, mutexes, reference counting through `get_device()`/`put_device()`, and string helpers.
- Public enclosure service definitions from `<linux/enclosure.h>`.

## Integration Points

- Storage, SCSI, SES, or platform enclosure providers register enclosures and components through the exported GPL symbols.
- User space discovers enclosures under `/sys/class/enclosure/` and per-component attributes under component devices.
- Real devices gain backlinks named `enclosure_device:<component-name>`, while enclosure components gain a `device` link to the associated real device.
- Provider callbacks bridge sysfs state to hardware-specific enclosure services.

## Risks

- `enclosure_for_each_device()` holds the global mutex while invoking caller code, so slow or sleeping callbacks can block all enclosure list operations.
- Component sysfs setters generally return success even if the provider lacks the corresponding setter, except for status parsing; callers must account for unsupported operations.
- Several setters use `simple_strtoul()` without strict trailing validation for numeric attributes.
- Link removal checks `kobj.sd` because external circumstances may remove links; this indicates sysfs lifetime interactions can be subtle.
- `enclosure_unregister()` swaps callbacks to null only after unregistering components, so callback users must respect device lifetime and provider teardown ordering.

## Test/Build Signals

- Build signal: exports GPL enclosure service symbols and registers a class at module init.
- Runtime signal: registering an enclosure should create `/sys/class/enclosure/<name>/components` and optional `id`.
- Component signal: registering components should expose the expected attributes and unique names even when duplicate names are supplied.
- Link signal: adding/removing associated devices should create/remove reciprocal sysfs links cleanly.
- Teardown signal: unregister should remove components and enclosure devices without dangling device references.
