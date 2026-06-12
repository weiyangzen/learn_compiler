# Research: sources/linux/drivers/nvdimm/dimm.c

## Purpose

This file is the NVDIMM device driver. It probes individual DIMM devices, initializes security events, reads namespace-label-area properties and label data, reserves DPA described by active labels, and releases per-DIMM driver data on removal.

## Important APIs/Data Structures

- `nvdimm_probe()` creates and initializes `struct nvdimm_drvdata` for a DIMM.
- `nvdimm_remove()` clears driver data under the bus lock and drops the driver-data reference.
- `nvdimm_driver` registers as `ND_DRIVER_DIMM` with probe/remove callbacks.
- `nvdimm_init()` and `nvdimm_exit()` register/unregister this driver from the NVDIMM bus.

## Control Flow

- Probe first sets up security events and checks whether the DIMM supports namespace config-data commands.
- It clears stale locked state, allocates `nvdimm_drvdata`, initializes its DPA root, namespace-index markers, device pointer, and kref.
- It attempts security unlock, reads namespace area geometry, handles `-EACCES` as a locked DIMM indication where appropriate, and initializes label data.
- Under the bus lock, if a valid current namespace index exists, it reserves DPA for all active labels and marks the DIMM as labeling-capable.
- Remove clears `dev_get_drvdata()` under the bus lock and calls `put_ndd()`, which releases labels and DPA state when the kref reaches zero.

## Dependencies

- Uses label initialization and DPA reservation helpers from `label.c` and `dimm_devs.c`.
- Uses security helpers declared in `nd-core.h`.
- Uses config-data accessors implemented in `dimm_devs.c`.
- Registers through the bus driver framework in `bus.c`.

## Integration Points

- Region namespace discovery later consumes `nvdimm_drvdata` through `to_ndd()` and active-label lists.
- Namespace provisioning depends on the DPA reservations made during DIMM probe.
- Security/locked state affects namespace probe decisions in `namespace_devs.c`.

## Risks

- `-EACCES` has different meanings depending on whether namespace-area properties or label data failed; the code intentionally allows enumeration in one case and fails probe in the other.
- Label/DPA reservation must run under the bus lock to serialize against region activation and sysfs provisioning.
- If a DIMM lacks config-data support but is marked as requiring labels, probe fails rather than treating it as unlabeled.

## Test/Build Signals

- Build signal is successful registration of the `nvdimm` driver and `MODULE_ALIAS_ND_DEVICE(ND_DEVICE_DIMM)`.
- Probe tests should cover non-labeling DIMMs, labeling DIMMs, locked DIMMs, missing config-data commands, invalid labels, and DPA reservation failures.
- Runtime signals include DIMM `flags`, `available_slots`, security attributes, and region namespace discovery based on active labels.
