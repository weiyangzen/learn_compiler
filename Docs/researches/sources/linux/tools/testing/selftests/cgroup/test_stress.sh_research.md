# Research: sources/linux/tools/testing/selftests/cgroup/test_stress.sh

## Purpose
This wrapper runs the cgroup core selftest repeatedly while background stressors mutate cgroup state. It is designed to expose races in core cgroup operations under concurrent fork and subtree-control toggling.

## Important APIs/Data Structures
The script has no functions of its own; it invokes `with_stress.sh` with `-s subsys -s fork` and runs `${OUTPUT:-.}/test_core`.

## Control Flow
Execution is delegated entirely to `with_stress.sh`. The selected stressors repeatedly toggle a controller in `cgroup.subtree_control` and fork short-lived `/usr/bin/true` processes while `test_core` loops for the configured duration.

## Dependencies
It depends on bash, the adjacent `with_stress.sh`, a built `test_core` binary in `${OUTPUT:-.}`, cgroup v2, and the dependencies of the stress harness.

## Integration Points
This file composes the generic stress harness with the core cgroup C test. It is a higher-level regression runner rather than a standalone test implementation.

## Risks
The wrapper assumes it is run from a directory where `./with_stress.sh` is valid. Failures may originate from `test_core`, stress setup, or environment inability to enable the selected controller.

## Test/Build Signals
The exit code is the exit code returned by `with_stress.sh`. A nonzero result indicates either stress setup failure or `test_core` failure under stress.
