# Research: sources/linux/drivers/i2c/i2c-mux.c

## Purpose

This file implements the generic I2C mux core. It lets mux, switch, arbitrator, and gate drivers expose each downstream channel as a child `i2c_adapter` while selecting and optionally deselecting the underlying hardware around every transfer.

## Important APIs/Data Structures

- `struct i2c_mux_priv` stores the child adapter, dynamic algorithm, owning `i2c_mux_core`, and channel ID.
- `i2c_mux_alloc` allocates a mux core and optional private data, records parent adapter, device, mux mode flags, and select/deselect callbacks.
- `i2c_mux_add_adapter` creates a child adapter for a channel and registers it through the I2C core.
- `i2c_mux_del_adapters` removes all child adapters and sysfs links.
- `i2c_root_adapter` walks device ancestry to find the root I2C adapter above nested muxes.
- Lock operations differ for mux-locked versus parent-locked topologies.

## Control Flow

- Child adapter transfer callbacks select the channel, call either locked or unlocked parent I2C/SMBus transfer helpers, then call optional deselect.
- Functionality callbacks report the parent adapter's functionality.
- `i2c_mux_add_adapter` creates a per-channel algorithm that mirrors parent transfer capabilities, copies parent retry/timeout/quirks, chooses lock operations, assigns OF/ACPI companion data, registers the child adapter, and creates `mux_device` plus `channel-N` sysfs links.
- OF channel-node assignment supports `i2c-mux`, `i2c-arb`, and `i2c-gate` child layouts as well as older direct-child layouts.
- Deletion removes sysfs links, unregisters adapters, releases OF node references, and frees per-channel private allocations in reverse order.

## Dependencies

- Public I2C mux definitions from `linux/i2c-mux.h`.
- I2C core transfer, adapter registration, locking, OF, ACPI, and sysfs APIs.
- Parent adapter algorithm callbacks and locking contracts.
- Device-tree channel `reg` properties for OF-backed channel association.

## Integration Points

- Concrete mux drivers in `drivers/i2c/muxes` call `i2c_mux_alloc`, fill private data, and add adapters for their channels.
- I2C core address-busy checks and `/dev/i2c-*` both rely on mux child adapters appearing as normal I2C adapters.
- OF and ACPI child channel nodes allow devices behind muxes to be automatically populated on the created child adapters.
- Sysfs links expose the relationship between mux device and channel adapters for diagnostics.

## Risks

- Lock-mode selection is critical: wrong `mux_locked` usage can deadlock or allow unsafe concurrent channel switching.
- Select/deselect callbacks run inside transfer paths and must be reliable under adapter locking.
- Atomic transfer fields are derived from parent capabilities; mismatches can break late shutdown transfers.
- OF node matching by channel `reg` must match hardware channel IDs or downstream devices attach to the wrong bus.
- Child adapter removal must happen before mux device resources disappear.

## Test/Build Signals

- Build signal: mux core exports `i2c_mux_alloc`, `i2c_mux_add_adapter`, `i2c_mux_del_adapters`, and `i2c_root_adapter`.
- Runtime signal: each channel appears as a new `i2c-N` adapter and sysfs links connect it to the mux device.
- Transfer signal: selecting a channel before parent transfer and optional deselect after transfer should be visible through driver debug or hardware state.
- Teardown signal: removing a mux driver unregisters all child adapters and releases OF references without leaked links.
