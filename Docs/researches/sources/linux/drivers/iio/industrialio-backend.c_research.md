# Research: sources/linux/drivers/iio/industrialio-backend.c

## Purpose
- Implements the IIO backend framework used when a frontend IIO converter delegates transport, buffering, interface calibration, or data-path configuration to one or more backend devices.
- Provides a provider/consumer registry: backends register with `devm_iio_backend_register()`, and frontend drivers acquire them through firmware references with `devm_iio_backend_get()` or related fwnode helpers.
- Wraps backend-specific `struct iio_backend_ops` callbacks behind validated exported APIs and optional debugfs helpers.

## Important APIs/data structures
- `struct iio_backend` is the internal registry object holding list linkage, backend ops, provider device, frontend device, owner module, private data, name, capabilities, debug cached register address, and frontend-relative index.
- `struct iio_backend_buffer_pair` keeps a backend/buffer pair for device-managed buffer cleanup.
- `iio_back_list` and `iio_back_lock` are the global backend registry and mutex protecting lookup/registration.
- Public exported APIs include channel enable/disable, backend enable/disable, data format/source selection, sample rate, test pattern, channel status, IO delay, sample trigger, raw reads, interface type, data size, oversampling ratio, channel-spec extension, capability checks, filter type, data alignment, lane count, DDR/data stream control, transfer address, backend acquisition, private-data lookup, backend registration, and backend-owned buffer request.
- Debugfs-facing helpers include `iio_backend_debugfs_add()` and `iio_backend_debugfs_print_chan_status()` when debugfs support is configured.

## Control flow
- Providers call `devm_iio_backend_register()`, which validates `info->ops`, allocates `struct iio_backend`, records ops/caps/name/owner/device/private data, inserts it into `iio_back_list`, and registers a devm action that removes it later.
- Consumers call `devm_iio_backend_get()` or `devm_iio_backend_fwnode_get()`. The helper resolves an `io-backends` firmware reference, optionally indexes through `io-backend-names`, searches the backend list by fwnode, pins the provider module, adds a managed release action, creates a device link to the supplier, records the frontend device, and returns the backend.
- Most exported configuration APIs validate enum or scalar inputs, then dispatch through the matching backend op using the common op-call macros from the included backend interface.
- `devm_iio_backend_request_buffer()` asks the backend for a buffer and registers a cleanup action that calls the backend `free_buffer` op.
- `iio_backend_extend_chan_spec()` lets a backend modify a frontend channel spec, but rejects replacement of existing frontend `ext_info` and rejects backend ext-info handlers that are not the framework's get/set helpers.
- Debugfs registration creates per-backend frontend debugfs directories, name files, and direct register access files if the backend supports the needed operations.

## Dependencies
- Depends on Linux device, firmware property/fwnode, device-link, module reference, list, mutex, debugfs, cleanup, and allocation APIs.
- Depends on public IIO backend and core declarations from `<linux/iio/backend.h>` and `<linux/iio/iio.h>`.
- Uses provider-supplied `struct iio_backend_info` and `struct iio_backend_ops` callbacks for all hardware-specific behavior.

## Integration points
- Frontend drivers integrate through firmware properties named `io-backends` and optionally `io-backend-names`.
- Provider lifetime is tied to consumer lifetime with `try_module_get()`, devm cleanup, and `device_link_add(..., DL_FLAG_AUTOREMOVE_CONSUMER)`.
- Channel `ext_info` integration assumes single-backend frontends unless the frontend supplies a more precise backend selection path in higher-level code.
- Backend-requested buffers plug into the broader IIO buffer core as `struct iio_buffer` instances owned by backend ops.
- Debugfs output integrates with each IIO device's debugfs directory and backend-specific register/status operations.

## Risks
- The fallback ext-info lookup by frontend parent is ambiguous for frontends with multiple backends; the file warns and returns `-ENODEV` in that case.
- The registry is global and fwnode lookup returns `-EPROBE_DEFER` if the provider has not registered yet, so probe ordering must be handled by consumers.
- Provider callbacks are optional through the op-call layer; missing operations surface as errors at runtime rather than compile time.
- `back->frontend_dev` is a single pointer, so assumptions around one active frontend relationship per backend matter.
- Debugfs register access caches one address per backend and relies on backend callbacks for validation and side effects.

## Test/build signals
- Build signals include namespace exports under `IIO_BACKEND` and successful compilation against `<linux/iio/backend.h>` callback definitions.
- Runtime signals are successful frontend probe after firmware backend lookup, device-link creation, backend module pinning, and absence of `-EPROBE_DEFER` once providers register.
- Debugfs tests can validate `direct_reg_access`, backend name files, and channel status reporting when backend debugfs ops exist.
- Functional tests should exercise invalid enum validation, missing op handling, multi-backend lookup behavior, devm cleanup, and buffer request/free lifecycle.
