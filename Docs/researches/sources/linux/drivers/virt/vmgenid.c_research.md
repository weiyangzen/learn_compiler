# Research: sources/linux/drivers/virt/vmgenid.c

## Purpose

`vmgenid.c` implements the Virtual Machine Generation ID platform driver. It reads a 16-byte generation ID exposed by firmware and feeds it into the random subsystem when the ID changes, allowing the kernel to react to VM clone, fork, or restore events with fresh randomness.

## Important APIs/Data Structures

- `VMGENID_SIZE` is 16 bytes.
- `struct vmgenid_state` stores a mapped pointer to the next firmware ID and a local copy of the current ID.
- `setup_vmgenid_state()` initializes state and adds initial device randomness.
- `vmgenid_notify()` compares old and new IDs and calls `add_vmfork_randomness()` on changes.
- ACPI match IDs are `VMGENCTR` and `VM_GEN_COUNTER`; OF compatible is `microsoft,vmgenid`.
- Driver registration uses `module_platform_driver()`.

## Control Flow

Probe allocates `vmgenid_state`, then chooses OF or ACPI setup based on `dev->of_node`. The OF path maps the first platform resource, initializes state, gets IRQ 0, and requests a shared interrupt handler that calls `vmgenid_notify()`. The ACPI path evaluates the `ADDR` method, validates a two-integer package, combines it into a physical address, maps 16 bytes with `devm_memremap()`, initializes state, installs an ACPI device notify handler, and stores driver data.

On notification, the driver copies the old ID, refreshes `this_id` from mapped memory, and only calls `add_vmfork_randomness()` if the ID actually changed.

## Dependencies

The driver depends on platform devices, ACPI when enabled, OF matching, interrupt handling, devm-managed memory/resource APIs, and the random subsystem APIs `add_device_randomness()` and `add_vmfork_randomness()`.

## Integration Points

- Firmware exposes the VM generation ID through ACPI `ADDR` or a device-tree resource.
- Randomness integration is the main kernel-facing effect.
- ACPI notifications and OF IRQs are transport-specific event sources for the same state update.

## Risks

- ACPI object parsing is strict; malformed `ADDR` packages return `-EINVAL`.
- The ACPI physical address is composed from two integer elements; field order and width must match firmware expectations.
- `dev->driver_data` is assigned only after notification/IRQ setup, so handlers rely on setup ordering.
- There is no explicit ACPI notify removal in this file; devm mappings are automatic, but handler lifetime depends on platform driver teardown behavior.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_ACPI`. Runtime signals include platform probe through ACPI or OF, successful mapping of the 16-byte ID, initial call to `add_device_randomness()`, notification/IRQ delivery, and `add_vmfork_randomness()` only when the ID changes.
