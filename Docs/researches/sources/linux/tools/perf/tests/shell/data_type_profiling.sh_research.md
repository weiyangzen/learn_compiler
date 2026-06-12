# Research: sources/linux/tools/perf/tests/shell/data_type_profiling.sh

## Purpose
Tests `perf annotate --code-with-type` for Rust and C workloads recorded with `perf mem`.

## Important APIs/Data Structures
Arrays `testtypes` and `testprogs`, `perf mem record`, `perf annotate --code-with-type`, and Rust feature check `perf check feature -q rust`.

## Control Flow
The script first skips if no PMU supports memory events. It records Rust and C workloads in file and pipe modes, annotates them, and greps for expected data type headers.

## Dependencies
Requires perf mem support, `code_with_type` Rust workload when testing Rust, `datasym` C workload, and type-aware annotation support.

## Integration Points
Connects memory sampling, language/debug type information, pipe input handling, and annotate rendering.

## Risks
Rust case can skip if workload support is not built; memory PMU availability is hardware dependent.

## Test/Build Signals
Exit 2 for unsupported perf mem, 1 for record/annotation missing type output, 0 for pass.
