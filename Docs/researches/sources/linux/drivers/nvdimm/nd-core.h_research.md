# Research: sources/linux/drivers/nvdimm/nd-core.h

## Purpose

This private header defines libnvdimm core objects that are hidden from public headers and declares cross-file helpers for bus, DIMM, namespace, claim, security, and DPA management.

## Important APIs/Data Structures

- `struct nvdimm_bus` contains the provider descriptor, wait queue, device, probe/ioctl activity counters, mapping list, reconfiguration mutex, and badrange state.
- `struct nvdimm` contains provider data, command mask, device object, busy count, flush write-pending queue data, DIMM ID, security state, delayed work, and firmware ops.
- `nvdimm_security_flags()` queries provider security state and warns if mutually exclusive states are reported together.
- Declarations cover bus registration internals, seed creation, namespace attachment, DPA accounting, label slot counting, ndctl creation, and namespace I/O enablement.
- Conditional inline stubs handle missing `CONFIG_NVDIMM_KEYS` and `CONFIG_ND_CLAIM`.

## Control Flow

- C files include this header to share private object layouts without exporting them through public libnvdimm interfaces.
- Bus registration and device creation code populate `struct nvdimm_bus` and `struct nvdimm`.
- Security sysfs and DIMM probe code use the embedded security fields and conditional helper declarations.
- Namespace and claim code rely on the declared helpers to coordinate seed creation, attachment, and DPA reservation.

## Dependencies

- Includes public libnvdimm, device, size, mutex, and NVDIMM headers plus the local `nd.h`.
- The structures depend on `struct nvdimm_bus_descriptor`, security ops, firmware ops, badrange, delayed work, resource arrays, and kernfs nodes.

## Integration Points

- `bus.c` owns `struct nvdimm_bus` lifecycle and ndctl device creation.
- `dimm_devs.c` owns `struct nvdimm` lifecycle, sysfs, security, firmware, and DPA helpers.
- `core.c` uses bus internals for global mapping and lock helpers.
- `claim.c` and `namespace_devs.c` use the private helper declarations to attach namespaces and enable namespace I/O.

## Risks

- This header encodes private cross-file contracts; changing fields affects multiple implementation files at once.
- Security flag validation only warns on impossible provider states; callers still need robust handling of inconsistent hardware/provider responses.
- Conditional stubs return `-EOPNOTSUPP` or `-ENXIO`, so callers must treat feature-disabled builds as ordinary failures.
- Bus lock expectations are not enforced by type signatures; many helpers rely on callers holding `reconfig_mutex`.

## Test/Build Signals

- Build matrix should cover keys enabled/disabled and ND claim enabled/disabled to validate inline stubs and real implementations.
- Security tests should check each passphrase type and invalid mutually exclusive state reporting.
- Cross-file compile failures are likely when object fields or helper prototypes drift from implementations.
