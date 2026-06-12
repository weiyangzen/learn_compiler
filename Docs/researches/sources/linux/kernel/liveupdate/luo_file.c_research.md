# Research: sources/linux/kernel/liveupdate/luo_file.c

## Purpose
`luo_file.c` manages file descriptor preservation for LUO. It registers file handlers, preserves selected files into KHO-backed serialized records, freezes them before kexec, deserializes them in the next kernel, retrieves file descriptors by token, and finishes ownership cleanup.

## Important APIs and Data Structures
The core private structure is `struct luo_file`, which binds a handler, file pointer, serialized data handle, private runtime data, retrieve status, token, mutex, and list node. Global registries are `luo_file_handler_list` and `luo_preserved_files` xarray. Public/internal APIs include `liveupdate_register_file_handler()`, `liveupdate_unregister_file_handler()`, `luo_preserve_file()`, `luo_file_unpreserve_files()`, `luo_file_freeze()`, `luo_file_unfreeze()`, `luo_retrieve_file()`, `luo_file_finish()`, and `luo_file_deserialize()`.

## Control Flow
Preservation validates unique tokens, pins the file and handler module, rejects duplicate preserved IDs through xarray, preserves dependent FLBs, calls the handler `preserve()` callback, and records the result. Freeze calls optional per-file `freeze()` callbacks and serializes compatible strings, tokens, and data; failures unfreeze prior successes. Retrieval matches a token and calls handler `retrieve()` once. Finish checks `can_finish()`, calls `finish()`, releases refs, and frees preserved metadata.

## Dependencies
It depends on file references, modules, xarray, KHO allocation/free APIs, LUO ABI structs, list-private accessors, and FLB helpers from `luo_flb.c`.

## Integration Points
`luo_session.c` owns per-session `luo_file_set` objects and calls this file for session ioctls and serialization. Subsystems integrate by registering `struct liveupdate_file_handler`.

## Risks
Callback ordering, module references, duplicate file IDs, and partial deserialization are high-risk. Deserialization intentionally leaks partial restored state on error because safe unwind is not guaranteed. Handler callbacks define correctness for device and memory state.

## Test/Build Signals
Tests should cover handler registration duplicates, preserve/retrieve token behavior, freeze rollback, finish retry after `-EBUSY`, xarray duplicate rejection, module refcounts, and KHO memory release with `kho_restore_free()`.
