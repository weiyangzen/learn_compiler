# Research: sources/linux/drivers/nvdimm/core.c

## Purpose

This file is the top-level libnvdimm core initialization and shared utility layer. It owns global bus list locking, shared resource mappings, UUID and size sysfs helpers, bus attribute groups, firmware activation attributes, badrange registration, and ordered module init/exit for bus, DIMM, region, and label subsystems.

## Important APIs/Data Structures

- `nvdimm_bus_list` and `nvdimm_bus_list_mutex` track active NVDIMM buses for ioctl lookup and teardown.
- `nvdimm_bus_lock()`, `nvdimm_bus_unlock()`, and `is_nvdimm_bus_locked()` wrap the per-bus `reconfig_mutex`.
- `struct nvdimm_map` tracks shared physical mappings with krefs, offsets, sizes, memremap/ioremap pointer, and bus list linkage.
- `devm_nvdimm_memremap()` maps shared resources once per bus and releases references through devm actions.
- `nd_fletcher64()` supplies checksum calculation for label indexes and generic superblocks.
- `nd_uuid_store()`, `nd_size_select_show()`, and `nd_size_select_store()` implement common sysfs parsing/display helpers.
- `nvdimm_bus_attribute_groups` includes commands, provider, wait_probe, and optional firmware activation attributes.

## Control Flow

- `libnvdimm_init()` registers the bus layer, DIMM driver, region driver, and initializes label GUID/UUID constants.
- `devm_nvdimm_memremap()` takes the bus lock, reuses an existing mapping by offset or creates one, then registers a devm put action.
- `wait_probe_show()` optionally calls the provider flush hook, synchronizes async work, and locks/unlocks all region and namespace children to drain probe activity.
- Bus firmware activation reports capability/state and performs live or quiesced activation depending on sysfs input.
- `libnvdimm_exit()` verifies bus list cleanup and tears down region, DIMM, bus, and device ID state.

## Dependencies

- Uses private bus definitions from `nd-core.h` and shared declarations from `nd.h`.
- Calls initialization/exit routines implemented in bus, DIMM, region, and label files.
- Depends on provider firmware ops and badrange helpers to expose bus-level firmware and poison-range state.
- Uses kernel resource mapping, devm, kref, mutex, hibernation quiet execution, and sysfs attribute mechanisms.

## Integration Points

- All claim, namespace, BTT, DAX, and DIMM reconfiguration paths rely on the bus lock helpers defined here.
- `claim.c`, `label.c`, and `btt_devs.c` rely on `nd_fletcher64()`, `nd_uuid_store()`, and size-selection helpers.
- Provider drivers use `nvdimm_bus_add_badrange()` and `devm_nvdimm_memremap()` for shared hardware resources.
- The sysfs groups defined here are attached to NVDIMM bus devices created in `bus.c`.

## Risks

- Shared mapping lookup is keyed only by offset; callers must not request conflicting sizes or mapping modes for the same offset.
- `devm_nvdimm_memremap()` requires bus serialization for mapping-list mutation; missing locking would corrupt reference accounting.
- Firmware activation can use `hibernate_quiet_exec()`, so callbacks must tolerate quiesced system context.
- The module init ordering is strict: bus registration must precede DIMM/region drivers, while teardown must run in reverse with buses removed.

## Test/Build Signals

- Build should resolve all subsystem init/exit dependencies and exported symbols used by other NVDIMM files.
- Runtime signals include `/sys/bus/nd/devices/ndbus*/commands`, `provider`, `wait_probe`, and optional `firmware/*` attributes.
- Mapping tests should request the same shared offset from multiple devices and verify one mapping persists until the last devm action releases it.
- Firmware tests should cover missing ops, unsupported capability, idle/busy/armed states, and live vs quiesced activation.
