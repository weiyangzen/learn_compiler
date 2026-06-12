# Research: sources/linux/drivers/mfd/syscon.c

## Purpose

This file implements the generic syscon registry. It creates or registers shared MMIO regmaps for Device Tree nodes and exports lookup APIs by node, compatible string, or phandle.

## Important APIs/Data Structures

- `struct syscon` stores a device node, regmap, optional reset pointer, and list link.
- `syscon_list` and `syscon_list_lock` serialize global syscon registration and lookup.
- `of_syscon_register()` maps a DT resource and initializes a regmap with DT-selected endianness, IO width, optional hwspinlock, optional clock, and optional reset.
- `of_syscon_register_regmap()` registers an externally created regmap for a node.
- Exported lookups include `device_node_to_regmap()`, `syscon_node_to_regmap()`, `syscon_regmap_lookup_by_compatible()`, `syscon_regmap_lookup_by_phandle()`, `_args()`, and `_optional()`.

## Control Flow

Lookups call `device_node_get_regmap()`, which locks the global list, searches for an existing entry, and optionally creates one. Creation resolves and maps the first DT resource, configures regmap endianness and width from properties, optionally attaches a hardware spinlock, initializes the MMIO regmap, optionally attaches a clock and deasserts reset, then adds the syscon to the list. Phandle helpers parse nodes and arguments before delegating to `syscon_node_to_regmap()`.

## Dependencies

The file depends on OF address/phandle helpers, regmap MMIO, clocks, resets, optional hardware spinlocks, list and mutex primitives, and cleanup helpers.

## Integration Points

Many drivers use the exported syscon lookup APIs to share SoC control registers by compatible or phandle. Drivers that manage their own regmap can call `of_syscon_register_regmap()` so later syscon lookups return that existing regmap.

## Risks

Resources created by `of_syscon_register()` are global and not tied to a device lifetime, so cleanup is minimal by design. Optional clock/reset handling only occurs when `check_res` is true, which differs between `device_node_to_regmap()` and `syscon_node_to_regmap()`. Hardware spinlock ID zero has special handling depending on `CONFIG_HWSPINLOCK`, so configuration differences can change locking behavior. Duplicate external registration returns `-EEXIST`.

## Test/Build Signals

Build signals include exported syscon symbols and optional hwspinlock paths. Runtime tests should cover endianness properties, `reg-io-width`, small resource rejection, clock/reset-managed syscons, duplicate registration, phandle argument return values, and optional phandle lookup returning NULL on `-ENODEV`.
