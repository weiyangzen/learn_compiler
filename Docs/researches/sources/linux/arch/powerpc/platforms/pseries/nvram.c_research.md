# Research: sources/linux/arch/powerpc/platforms/pseries/nvram.c

## Purpose
Provides the pSeries NVRAM backend for `/dev/nvram`-style access and RTAS/oops log partition handling. It wires RTAS fetch/store services into `ppc_md` and tracks whether writing a new error log would overwrite an unread RTAS event.

## Important APIs/data structures
- Backend ops: `pSeries_nvram_read()`, `pSeries_nvram_write()`, `pSeries_nvram_get_size()`.
- Error-log helpers: `nvram_write_error_log()`, `nvram_read_error_log()`, `nvram_clear_error_log()`, `clobbering_unread_rtas_event()`.
- Init helpers: `pseries_nvram_init_log_partitions()`, `pSeries_nvram_init()`.
- State: `nvram_size`, RTAS tokens `nvram_fetch`/`nvram_store`, static `nvram_buf`, `nvram_lock`, `last_unread_rtas_event`.

## Control flow
- `pSeries_nvram_init()` locates the OF `nvram` node, reads `#bytes`, resolves RTAS function tokens, logs the detected size, and installs the pSeries backend into `ppc_md`.
- Reads and writes are chunked in `NVRW_CNT` (32-byte) units while holding `nvram_lock`, with each chunk sent through RTAS fetch/store and copied to or from `nvram_buf`.
- `pseries_nvram_init_log_partitions()` scans NVRAM partitions and initializes RTAS log and oops partitions during machine arch init.
- Writing an RTAS error log updates timestamps so later panic/oops handling can detect unread firmware events.
- Clearing an error log writes `ERR_FLAG_ALREADY_LOGGED` at the partition index and resets the unread-event timestamp.
- `clobbering_unread_rtas_event()` compares partition overlap and age to decide whether a new panic/oops write would likely overwrite a still-unread RTAS record.

## Dependencies
- RTAS fetch/store services and the generic PowerPC NVRAM partition helpers.
- OF `nvram` node with `#bytes`.
- `ppc_md` machine descriptor hooks.
- Optional `CONFIG_PSTORE` timestamp tracking.

## Integration points
- Supplies the machine-wide NVRAM read/write/size callbacks used elsewhere in PowerPC code.
- Cooperates with RTAS log partition handling and panic/oops persistence.

## Risks
- Operations assume the static `nvram_buf` is RTAS-addressable and within the first 4 GB.
- Errors during chunked RTAS transfers abort the whole read/write with `-EIO`.
- The unread-event protection is time-based and heuristic; long delays in userspace log consumers can still cause overwrites.

## Test/build signals
- Init should print detected NVRAM size and install `ppc_md` callbacks.
- Partition scan and error-log helpers are observable through RTAS/oops logging behavior rather than standalone interfaces.
