# Research: sources/linux/tools/testing/selftests/firmware/fw_filesystem.sh

## Purpose
Validates firmware loading from configured filesystem paths, asynchronous requests, platform fallback, batched firmware requests, partial reads, missing-file cases, and compressed firmware.

## Important APIs/Data Structures
Uses test-firmware sysfs controls such as `trigger_request`, `trigger_async_request`, `reset`, `config_*`, `trigger_batched_requests`, `read_firmware`, and compression helpers for XZ/ZSTD.

## Control Flow
Performs initial single-request checks, then configures batched request modes and loops over sync, into-buffer, direct, nowait uevent, and nowait custom paths. It repeats tests for present files, missing files, and optional compressed-only/both-file cases.

## Dependencies
Requires sourced `fw_lib.sh`, root, test firmware module, writable firmware class path parameter, optional platform trigger, and optional compression tools.

## Integration Points
Core filesystem firmware test called by `fw_run_tests.sh` under current or emulated firmware loader configurations.

## Risks
Heavy use of global config sysfs files means failed cleanup can affect later tests. Compression and fallback feature availability changes coverage.

## Test/Build Signals
Outputs `OK` for each batched subcase; errors are content mismatches, unexpected success for missing firmware, unsupported trigger skips, or command failures under `set -e`.
