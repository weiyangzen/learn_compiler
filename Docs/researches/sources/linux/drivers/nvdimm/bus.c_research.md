# Research: sources/linux/drivers/nvdimm/bus.c

## Purpose

This file implements the NVDIMM bus core: bus registration, driver matching/probing/removal, async device registration, ndctl/dimmctl ioctl routing, command envelope sizing, poison clearing, shared sysfs attributes, and ndctl class-device creation.

## Important APIs/Data Structures

- `nvdimm_bus_type` defines the `nd` bus with uevent, match, probe, remove, and shutdown callbacks.
- `nvdimm_bus_register()` and `nvdimm_bus_unregister()` create and destroy `struct nvdimm_bus` instances.
- `nd_device_register()`, `nd_device_register_sync()`, `nd_device_unregister()`, and `nd_synchronize()` manage async libnvdimm device lifecycles.
- `__nd_driver_register()` registers `struct nd_device_driver` instances against device-type bitmasks.
- `__nd_ioctl()` validates NVDIMM command descriptors, copies variable-size command envelopes, calls the bus provider `ndctl` method, and copies results back to userspace.
- `nvdimm_clear_poison()` sends ARS capability and clear-error commands, then updates bus badrange and region badblocks accounting.

## Control Flow

- Module init calls `nvdimm_bus_init()`, which registers the bus, allocates char majors for `ndctl` and `dimmctl`, registers the `nd` class, and registers the internal `nd_bus` driver.
- A provider calls `nvdimm_bus_register()`, then the internal bus driver creates the per-bus `ndctl<N>` class device and adds the bus to `nvdimm_bus_list`.
- Device probe pins the provider module for region devices, increments `probe_active`, calls the target driver's `probe`, advances region seed devices on success or unsupported status, and wakes waiters when probing drains.
- Ioctl opens store the minor in `file->private_data`; bus and DIMM ioctls find the matching bus/DIMM, increment `ioctl_active`, process the command under device and bus locks, then decrement activity.
- Bus removal removes the bus from the global list, waits for ioctls, synchronizes async registrations, unregisters children, frees badrange entries, and destroys `ndctl<N>`.

## Dependencies

- Depends on private bus and DIMM definitions from `nd-core.h`, shared object definitions from `nd.h`, and PFN typing through `pfn.h`.
- Uses provider callbacks in `struct nvdimm_bus_descriptor`: `ndctl`, `clear_to_send`, `flush_probe`, firmware ops, command masks, and family masks.
- Uses kernel driver core, async domain, char devices, badblocks/badrange, `uaccess`, module refcounting, and block disk helpers.

## Integration Points

- `core.c` initializes this layer first and tears it down last.
- `dimm_devs.c`, `btt_devs.c`, `dax_devs.c`, and namespace code use `nd_device_register()` and bus matching to publish devices.
- `claim.c` and namespace/BTT code rely on `nvdimm_clear_poison()` and the bus reconfiguration lock.
- Userspace management tools talk to bus and DIMM command paths through `/dev/ndctl*` and `/dev/dimmctl*`.

## Risks

- Ioctl buffer sizing is command-specific and includes variable-size envelopes; mistakes can cause over-copy, under-copy, or bogus command submission.
- `ND_CMD_CLEAR_ERROR` is intentionally blocked if it would forget poison under active pmem consumers; bypassing that check risks stale badblock state.
- Async registration/unregistration uses parent references and kill-state races; reference imbalance can leak or prematurely free devices.
- Provider module pinning is tied to region enablement and must be paired correctly in remove/error paths.
- Probe-idle waiting temporarily drops locks, so callers must expect state to change while waiting.

## Test/Build Signals

- Build signals include successful registration of the `nd` bus, `ndctl`, and `dimmctl` char devices.
- Runtime signals include modalias strings, `devtype`, NUMA attributes, and `ndctl<N>` devices under the `nd` class.
- Ioctl tests should exercise read-only filtering, unsupported command masks, `ND_CMD_CALL` family masks, variable input/output sizing, and poison-clear accounting.
- Device lifecycle tests should cover async registration failures, region seed advancement, and bus removal while probes or ioctls are in flight.
