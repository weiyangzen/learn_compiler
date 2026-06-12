# Research: sources/gcc/libiberty/pex-common.c

## Purpose
This file holds the platform-independent state machine for libiberty’s process-execution pipeline API. It builds and tears down `pex_obj` instances, mediates between pipeline stages, manages temporary files versus pipes, records child identities and statuses, and exposes helpers such as `pex_run`, `pex_input_file`, `pex_input_pipe`, `pex_read_output`, `pex_read_err`, `pex_get_status`, `pex_get_times`, and `pex_free`.

## Important APIs/data structures
- `pex_init_common` allocates and initializes `struct pex_obj`.
- `pex_run_in_environment` is the core execution entry point; `pex_run` is a thin wrapper with `env == NULL`.
- `pex_input_file`, `pex_input_pipe`, `pex_read_output`, and `pex_read_err` manage pipeline I/O setup and collection.
- `pex_get_status_and_time` drives waiting through the platform hook table.
- `pex_add_remove` and `temp_file` manage temporary-file lifetime.

## Control flow
`pex_run_in_environment` closes any buffered input file, resolves the next input source, selects output routing based on `PEX_LAST` and `PEX_USE_PIPES`, optionally creates temporary files, configures stderr routing, and then dispatches to `obj->funcs->exec_child`. On success it appends the returned child handle to `obj->children`; on failure it closes descriptors and frees temporary names. Later, `pex_get_status_and_time` waits from `number_waited` to `count` through the platform `wait` hook and caches status/time arrays. `pex_free` closes outstanding descriptors/streams, waits if the caller forgot, removes registered temp files, invokes any system cleanup hook, and frees the object.

## Dependencies
It depends on `pex-common.h`, `libiberty.h`, `config.h`, `make_temp_file`, `concat`, `mkstemps`, stdio, errno, `close`, `fopen`, `fclose`, `memcpy`, `memset`, and the platform-specific `pex_funcs` implementation supplied by `pex_init` in each OS file.

## Integration points
This file is the hub for `pex-common.h`, `pex-one.c`, `pexecute.c`, and each platform backend (`pex-unix.c`, `pex-win32.c`, `pex-djgpp.c`, `pex-msdos.c`). Callers consume the public `pex_*` API while backends satisfy the `pex_funcs` contract.

## Risks
The logic mixes pipe-based and temp-file-based pipelines, so ownership of descriptors and filenames is easy to break. Several usage errors are detected only at runtime via `EINVAL`-style failures. Temporary-file cleanup depends on `pex_free`; leaking the object can leak files. Waiting is serialized through internal bookkeeping, so misuse can leave partial state or closed descriptors.

## Test/build signals
There is no standalone test harness here. The strongest build signal is the abstract `pex_funcs` contract: every platform backend must implement a compatible open/exec/close/wait model or disable unsupported features such as pipes.
