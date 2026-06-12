# Research: sources/linux/drivers/s390/crypto/pkey_base.c

## Purpose
`pkey_base.c` implements the protected-key base module: debug feature setup, RCU-protected handler registration, exported dispatch wrappers, optional handler module autoloading, and module init/exit around the `/dev/pkey` API.

## Important APIs/Data Structures
The file owns `pkey_dbf_info`, `handler_list_write_lock`, and the RCU `handler_list`. Exported functions include `pkey_handler_register()`, `pkey_handler_unregister()`, `pkey_handler_get_keybased()`, `pkey_handler_get_keytypebased()`, `pkey_handler_put()`, all `pkey_handler_*` dispatch helpers, and `pkey_handler_request_modules()`.

## Control Flow
Registration validates required match callbacks, pins the module long enough to safely add the handler, updates the RCU list, and synchronizes RCU. Lookup walks the handler list under RCU, tries to pin each module, and returns a matching handler with a module reference. Dispatch wrappers look up by key blob or key subtype, call the requested callback if present, and release the handler. Slowpath conversion snapshots up to ten slowpath-capable handlers and tries them until one succeeds.

## Dependencies
The file depends on Linux module, RCU list, cpufeature, debug, and `pkey_base.h`. Module init is gated by `S390_CPU_FEATURE_MSA`.

## Integration Points
`pkey_api.c` registers the misc device during `pkey_init()`. Handler modules such as `pkey_cca.c` register implementations. `pkey_key2protkey()` and ioctls rely on these dispatch wrappers.

## Risks
Module reference handling and RCU synchronization are critical for handler lifetime. `pkey_handler_request_modules()` names must match Kbuild module names. Slowpath handler count is capped by a fixed local array.

## Test/Build Signals
Signals include successful debug feature registration, `/dev/pkey` creation through `pkey_api_init()`, handler register/unregister debug logs, module autoload attempts, and correct `-ENODEV` when no handler supports a request.
