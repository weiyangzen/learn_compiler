# Research: sources/linux/drivers/block/zram/zcomp.c

## Purpose
This file is zram's compression backend dispatcher and per-CPU stream manager. It selects a backend by name, initializes shared parameters, allocates one compression stream per CPU through CPU hotplug state, and exposes uniform compress/decompress entry points to the rest of zram.

## Important APIs/Data Structures
- `backends[]`: compile-time registry of enabled `struct zcomp_ops` implementations, ending with a sentinel `NULL`.
- `struct zcomp`: owns the selected backend ops, shared parameters, per-CPU stream storage, and CPU-hotplug node.
- `struct zcomp_strm`: per-CPU stream with mutex, two-page compression buffer, one-page local copy buffer, and backend-private `zcomp_ctx`.
- Public APIs: `zcomp_create()`, `zcomp_destroy()`, `zcomp_stream_get()`, `zcomp_stream_put()`, `zcomp_compress()`, `zcomp_decompress()`, `zcomp_available_show()`, `zcomp_lookup_backend_name()`.

## Control Flow
- `zcomp_create()` validates that at least one backend was compiled in, looks up the requested backend name, allocates `struct zcomp`, and calls `zcomp_init()`.
- `zcomp_init()` allocates per-CPU `zcomp_strm` storage, lets the backend preprocess shared parameters, initializes each per-CPU mutex, and registers the compressor instance with `CPUHP_ZCOMP_PREPARE`.
- CPU hotplug then drives `zcomp_cpu_up_prepare()` and `zcomp_cpu_dead()`, which create or free the actual backend stream contexts and working buffers per CPU.
- `zcomp_stream_get()` loops until it locks a live stream on the current CPU, explicitly handling the race where migration happens after `raw_cpu_ptr()` but before locking.
- `zcomp_compress()` and `zcomp_decompress()` build a `zcomp_req` around the caller buffers and delegate into the selected backend ops.
- `zcomp_destroy()` unregisters the hotplug instance, releases backend parameters, frees per-CPU storage, and frees the compressor object.

## Dependencies
- Linux CPU-hotplug framework, per-CPU allocation, vmalloc/vzalloc, sysfs formatting helpers, and mutexes.
- Backend implementation headers for every selectable algorithm family.
- Shared interface definitions from `zcomp.h`.

## Integration Points
- Serves as the bridge between zram's higher-level driver logic and the concrete backend implementations.
- Uses the Kconfig/Makefile-selected backend set to populate runtime compressor availability.
- Exposes user-facing compressor listings through `zcomp_available_show()`, including bracket-marking of the active compressor.

## Risks
- The stream-get path deliberately handles CPU migration races; breaking that loop would create use-after-free windows during hotplug.
- Shared parameters are backend-owned after `setup_params()`, so backend cleanup must match `release_params()` exactly.
- Fixed buffer sizes assume page-oriented zram compression semantics: one page input, up to two pages output.

## Test/Build Signals
- Build signals include at least one backend being linked and the backend table remaining non-empty.
- Runtime signals include successful CPU-hotplug stream allocation, correct listing of available compressors, and successful compress/decompress calls across CPU online/offline events.
