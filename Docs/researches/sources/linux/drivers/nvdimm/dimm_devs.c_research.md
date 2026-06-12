# Research: sources/linux/drivers/nvdimm/dimm_devs.c

## Purpose

This file implements NVDIMM device creation, DIMM sysfs attributes, config-data read/write commands, driver-data lifetime, security and firmware attributes, and DPA resource accounting for namespace provisioning.

## Important APIs/Data Structures

- `__nvdimm_create()` allocates `struct nvdimm`, assigns an ID and char-device minor, initializes security and firmware ops, and registers the device.
- `nvdimm_get_config_data()` and `nvdimm_set_config_data()` chunk namespace-label-area command transfers by `max_xfer`.
- `struct nvdimm_drvdata` lifetime is controlled by `get_ndd()`, `put_ndd()`, and `nvdimm_drvdata_release()`.
- Sysfs attributes include `state`, `flags`, `commands`, `available_slots`, `security`, `frozen`, and optional `firmware/activate` and `firmware/result`.
- DPA helpers include `nd_pmem_available_dpa()`, `nd_pmem_max_contiguous_dpa()`, `nvdimm_allocate_dpa()`, `nvdimm_free_dpa()`, and `nvdimm_allocated_dpa()`.

## Control Flow

- DIMM creation initializes provider data, command mask, flush write-pending queue data, security state, firmware ops, delayed security work, and registers sync or async based on flags.
- Config reads/writes validate command support, bounds-check against `config_size`, allocate a command buffer, and loop until the requested byte range is transferred.
- Driver-data release frees all DPA child resources under the bus lock, releases cached label data, frees the object, and drops the DIMM device reference.
- DPA availability functions align allocations per region interleave width, account busy resources, optionally reserve free pmem capacity, and report available or contiguous capacity.
- Security sysfs writes wait for probe idle and require bus/device locking before delegating to security ops.

## Dependencies

- Uses bus provider `ndctl` callbacks and command masks from the NVDIMM bus descriptor.
- Uses namespace-label helpers from `label.c` and shared structures from `nd.h`.
- Uses security helper declarations from `nd-core.h`, including optional key support.
- Depends on region mapping fields and bus reconfiguration locking for DPA operations.

## Integration Points

- `dimm.c` uses config-data and DPA reservation routines during DIMM probe.
- `namespace_devs.c` uses DPA helpers to grow/shrink namespace allocations and to count extents.
- `bus.c` exposes DIMM ioctl access through `dimmctl` minors assigned here.
- Provider drivers call `__nvdimm_create()` to publish DIMMs under a bus.

## Risks

- Config-data transfer sizes are firmware-provider constrained; incorrect `max_xfer` handling can skip or overrun label data.
- DPA resource manipulation assumes the NVDIMM bus lock and ordered resource tree behavior.
- Alignment is per-DIMM slice of region interleave; errors in `dpa_align()` or busy accounting can create misaligned namespaces.
- Security state and overwrite work are asynchronous; deletion must freeze/cancel work before unregistering the device.

## Test/Build Signals

- Runtime sysfs should show supported DIMM commands, state, flags, available label slots, and conditional security/firmware attributes.
- Config-data tests should cover multi-chunk get/set, boundary overflow, provider errors, and status-code errors.
- DPA tests should cover allocation, grow, shrink, overlap rejection, alignment, max-contiguous reporting, and cleanup on driver-data release.
- Security tests should cover absent ops, frozen state, overwrite-in-progress rejection, and visibility of security attributes.
