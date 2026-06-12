# Research: sources/linux/tools/perf/tests/sdt.c

## Purpose
Tests SDT probe discovery through the build-id cache by embedding and locating a `DTRACE_PROBE(perf, test_target)` marker in the perf binary itself.

## Important APIs/Data Structures
Important routines are `target_function()`, `build_id_cache__add_file()`, `get_self_path()`, `search_cached_probe()`, and `test__sdt_event()`.

## Control Flow
When SDT and libelf support are compiled in, the test creates a temporary build-id directory, resolves `/proc/self/exe`, sets the build-id cache path, adds the current binary to the cache, opens the probe cache, verifies `sdt_perf:test_target`, calls the target function, and removes the temp directory.

## Dependencies
Requires `HAVE_SDT_EVENT`, `HAVE_LIBELF_SUPPORT`, `<sys/sdt.h>`, build-id helpers, probe-cache support, `/proc/self/exe`, and writable temporary storage.

## Integration Points
Registered as `Probe SDT events`; it checks that SDT notes are discovered and cached for later perf probe use.

## Risks
The active tracing part is still marked TODO, so the test validates discovery rather than event collection. Missing compile-time support causes a skip.

## Test/Build Signals
Pass requires successful build-id cache insertion and probe-cache lookup. Unsupported builds log a skip reason and return `TEST_SKIP`.
