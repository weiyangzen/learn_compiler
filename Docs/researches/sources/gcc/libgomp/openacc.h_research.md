# Research: sources/gcc/libgomp/openacc.h

## Purpose
Defines libgomp's public C/C++ OpenACC runtime API surface. It declares device, async, memory-management, update, attach/detach, and CUDA interop functions along with the key OpenACC enum types and nothrow annotations.

## Important APIs/Data Structures
- Enums:
- `acc_device_t` with values such as `acc_device_default`, `acc_device_host`, `acc_device_nvidia`, `acc_device_radeon`.
- `acc_device_property_t` for numeric and string property queries.
- `acc_async_t` with `acc_async_noval` and `acc_async_sync`.
- Public APIs:
- Device selection/query: `acc_get_num_devices`, `acc_set_device_type`, `acc_get_device_type`, `acc_set_device_num`, `acc_get_device_num`, `acc_get_property`, `acc_get_property_string`.
- Async control: `acc_async_test*`, `acc_wait*`, `acc_init`, `acc_shutdown`, `acc_on_device`.
- Memory/data management: `acc_malloc`, `acc_free`, `acc_copyin`, `acc_create`, `acc_copyout`, `acc_delete`, `acc_update_*`, `acc_map_data`, `acc_unmap_data`, `acc_deviceptr`, `acc_hostptr`, `acc_is_present`, `acc_memcpy_*`.
- Pointer association: `acc_attach*`, `acc_detach*`, finalize variants, and async variants.
- CUDA interop: `acc_get_current_cuda_device`, `acc_get_current_cuda_context`, `acc_get_cuda_stream`, `acc_set_cuda_stream`.
- `__GOACC_NOTHROW`: cross-language exception specification macro.

## Control Flow
- This header is declarative, but it encodes two notable interface behaviors:
- C++ callers get both `extern "C"` declarations and an inline typed overload for `acc_on_device(acc_device_t)` that forwards to the `int` ABI form.
- The comments document deliberate API choices, such as keeping some pointer parameters non-`const` for conformance with the OpenACC standard even when stricter typing would be more natural.

## Dependencies
- Includes `<stddef.h>`.
- Uses C++ language conditionals for `extern "C"` and noexcept/throw specifications.

## Integration Points
- Consumed directly by user C/C++ OpenACC code.
- Implementations for these declarations are spread across `oacc-init.c`, `oacc-async.c`, `oacc-mem.c`, `oacc-cuda.c`, and related runtime files.
- Enum values must stay synchronized with lower-level libgomp constants, as noted in comments.

## Risks
- This header is ABI-defining; enum renumbering or signature changes would break compiled applications.
- Several comments mention required synchronization with other headers/constants, so drift is a real maintenance risk.
- The large surface area spans core runtime, data management, and CUDA-specific extensions; partial implementation on some targets is expected and must remain well-defined.

## Test/Build Signals
- C and C++ compatibility is explicitly handled and should be exercised.
- Header comments note standard-version sensitivity and compatibility aliases, especially around older OpenACC naming.
