# Research: sources/linux/lib/tests/liveupdate.c

## Purpose
This file is an in-kernel test helper for the live update object mechanism. It registers a small set of test file-local blobs with a liveupdate file handler and verifies preserve/retrieve/finish data flow through deterministic magic handles.

## Important APIs/Data Structures
- `test_flbs[TEST_NFLBS]` holds three `struct liveupdate_flb` instances with `LIVEUPDATE_TEST_FLB_COMPATIBLE(i)` compatible strings.
- `test_flb_ops` supplies `.preserve`, `.unpreserve`, `.retrieve`, `.finish`, and `.owner`.
- `TEST_FLB_MAGIC_BASE` plus the FLB index is used as the preserved data token and expected retrieved object pointer.
- `liveupdate_test_register(struct liveupdate_file_handler *fh)` is the exported file-local entry point in this source.

## Control Flow
`liveupdate_test_register()` calls `liveupdate_test_init()` once under a static mutex. Initialization probes incoming data for each FLB with `liveupdate_flb_get_incoming()` and logs unexpected errors except `-ENODATA` and `-ENOENT`. Registration then iterates through all test FLBs and calls `liveupdate_register_flb()`. A duplicate registration of `test_flbs[0]` is attempted afterward and treated as success only when it returns `-EEXIST`.

## Dependencies
The file depends on live update public headers and directly includes `../../kernel/liveupdate/luo_internal.h`. It uses module infrastructure, cleanup guards, mutexes, error pointers, and logging.

## Integration Points
The test integrates with liveupdate file handlers via `liveupdate_test_register()`. The compatible names and FLB callbacks are intended to be consumed by the live update object framework across preserve, retrieve, and finish phases.

## Risks
The source includes an internal liveupdate header, so it is tightly coupled to non-public LUO internals. The retrieved object is a synthetic cast from a magic integer, suitable for testing but not a real object lifetime model. The duplicate-registration check logs an error if the API contract changes. Initialization is one-shot, so repeated registration calls after state changes will not re-probe incoming data.

## Test/Build Signals
The module declares GPL licensing and should build only when liveupdate support and the referenced internal header are present. Runtime signals are kernel log messages for preserve, unpreserve, retrieve, finish, successful registration, and unexpected errors.
