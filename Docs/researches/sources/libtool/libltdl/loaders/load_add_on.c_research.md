# Research: sources/libtool/libltdl/loaders/load_add_on.c

## Purpose
This file implements a BeOS-specific libltdl loader backend using the `load_add_on` API.

## Important APIs/data structures
- Exported entry point `load_add_on_LTX_get_vtable`.
- Standard loader callbacks `vl_exit`, `vm_open`, `vm_close`, and `vm_sym`.
- `lt_dlvtable` singleton named `lt_load_add_on`.
- BeOS APIs from `<kernel/image.h>`: `load_add_on`, `unload_add_on`, `get_next_image_info`, `get_image_symbol`.

## Control flow
`get_vtable` lazily allocates and initializes a singleton backend vtable. `vm_open` either loads the named add-on directly or, when passed a null filename, discovers the first image for the current process via `get_next_image_info` and loads that image name. It normalizes invalid image IDs to failure and records `CANNOT_OPEN`. `vm_close` delegates to `unload_add_on`, and `vm_sym` calls `get_image_symbol` for an arbitrary symbol type, recording `SYMBOL_NOT_FOUND` on failure. `vl_exit` clears the singleton pointer.

## Dependencies
- Internal libltdl headers.
- BeOS kernel image API headers and status codes like `B_OK`.

## Integration points
- Participates in the common libltdl loader registry via `lt_dlvtable`.
- Uses internal libltdl error-setting helpers for backend-neutral diagnostics.

## Risks
- The null-filename behavior chooses the first image returned by `get_next_image_info`, which may not always match the caller’s intuitive “main module” expectation.
- `vm_sym` passes `address` rather than `&address` to `get_image_symbol` in the visible code, which looks suspicious and may rely on API specifics or represent a defect.
- As with other loaders, the singleton allocation is never explicitly freed.

## Test/build signals
- Build is platform-gated on BeOS headers/APIs.
- Runtime loader success is signaled by positive `image_id` results and successful `get_image_symbol` lookups; failures are mapped to canonical libltdl errors.
