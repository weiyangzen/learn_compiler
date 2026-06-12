# Research: sources/libtool/libltdl/libltdl/lt_dlloader.h

## Purpose
This public/internal header defines libltdl’s dynamic-loader plugin interface: the vtable shape, loader/handle opaque types, loader registration APIs, and callback signatures that backend implementations must satisfy.

## Important APIs/data structures
- Opaque types: `lt_dlloader`, `lt_module`, `lt_user_data`, `lt_dladvise`.
- Callback typedefs:
  - `lt_module_open`
  - `lt_module_close`
  - `lt_find_sym`
  - `lt_dlloader_init`
  - `lt_dlloader_exit`
- `lt_dlloader_priority` enum with `LT_DLLOADER_PREPEND` and `LT_DLLOADER_APPEND`.
- `lt_dlvtable` struct containing loader name, symbol prefix, callbacks, user data, and insertion priority.
- Loader registry APIs: `lt_dlloader_add`, `lt_dlloader_next`, `lt_dlloader_remove`, `lt_dlloader_find`, `lt_dlloader_get`.
- Optional debug helper `lt_dlloader_dump`.

## Control flow
The header defines the control contract rather than implementing it. A loader backend exports a `lt_get_vtable`-compatible function that fills a `lt_dlvtable`. Core libltdl code registers that vtable, later calling its `init`, `module_open`, `find_sym`, `module_close`, and `exit` hooks as module operations occur. The `priority` field determines registry ordering among competing loaders.

## Dependencies
- Includes `<libltdl/lt_system.h>` for portability macros and symbol visibility.

## Integration points
- Every loader source in this work item implements this contract by exposing a renamed `get_vtable`.
- Core libltdl handle management and loader iteration logic depend on these types and functions.

## Risks
- Callback ABI stability is critical; mismatches break dynamic loading across all backends.
- `lt_dladvise` is intentionally opaque here but concretely defined in `lt__private.h`, creating a private/public split that must stay synchronized.
- Loader `user_data` lifetime is unspecified in this header and depends on registry behavior elsewhere.

## Test/build signals
- Successful registration and iteration of loader vtables is the primary runtime signal.
- Backend compilation against this header confirms callback signatures and field names remain compatible.
