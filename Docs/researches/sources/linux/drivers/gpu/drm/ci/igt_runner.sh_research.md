# Research: sources/linux/drivers/gpu/drm/ci/igt_runner.sh

## Purpose
This script runs IGT test suites inside DRM CI hardware or software-driver jobs, applying per-driver skip, flake, and expected-failure files before generating JUnit output.

## Important APIs/Data Structures
- `DRIVER_NAME` and `GPU_VERSION` select `/install/xfails/${DRIVER_NAME}-${GPU_VERSION}-{skips,flakes,fails}.txt`.
- `IGT_FORCE_DRIVER`, `PATH`, and `LD_LIBRARY_PATH` configure IGT execution.
- `TESTLIST` points to `/igt/libexec/igt-gpu-tools/ci-testlist.txt`.
- `CI_NODE_INDEX` and `CI_NODE_TOTAL` shard the caselist for parallel GitLab jobs.

## Control Flow
The script loads Mesa CI test environment helpers, dumps DRM debug state, optionally moves modules into `/lib/modules` and modprobes selected drivers, discovers xfail files, maps `uname -m` to artifact architecture, downloads and extracts `igt.tar.gz`, shards the test list if needed, ensures `core_getversion` always runs, executes `igt-runner`, emits JUnit with `deqp-runner junit`, checks lockdep state, and exits with the IGT or lockdep result.

## Dependencies
It depends on the IGT artifact built by `build-igt.sh`, `deqp-runner`, curl, tar with zstd support, kernel debugfs, optional module install payloads, and xfail files from the listed directory.

## Integration Points
`test.yml` sets `HWCI_TEST_SCRIPT` to this script for LAVA jobs and uses it in crosvm software-driver jobs. Xfail text files are consumed directly here through `--skips`, `--flakes`, and `--baseline` arguments.

## Risks
The download command pipes a `.tar.gz` artifact into `tar --zstd`, so artifact compression expectations must match the environment. Missing xfail files simply omit that filter, potentially making known issues fail jobs. Sharding modifies the test list in place; incorrect `CI_NODE_*` values can drop coverage. Lockdep failures only change success to exit 101 when IGT itself passed.

## Test/Build Signals
Signals include printed DRM state, successful driver module loading where applicable, downloaded `/igt`, a test list containing `core_getversion`, `failures.csv`, `junit.xml`, and exit codes from IGT or lockdep handling.
