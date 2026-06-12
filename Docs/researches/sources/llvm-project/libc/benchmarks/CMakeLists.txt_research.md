# Research: sources/llvm-project/libc/benchmarks/CMakeLists.txt

## Purpose
This CMake file configures LLVM libc CPU benchmarks and benchmark utility tests, or delegates to GPU benchmarks when the libc target OS is GPU.

## Important APIs/Data Structures
It defines `add_libc_benchmark_unittest()` and `add_libc_multi_impl_benchmark()`, creates the `google-benchmark-libc` external project, and declares targets such as `libc-benchmark`, `libc-memory-benchmark`, `json`, `libc-benchmark-util-tests`, and `libc.benchmarks.memory_functions.opt_host`.

## Control Flow
Configuration returns early unless `LIBC_INCLUDE_BENCHMARKS` is enabled. CPU builds find Threads, build Google Benchmark as an external project, define utility libraries/tests, generate per-implementation memory benchmark executables for supported CPU-feature variants, and add a Google Benchmark executable for optimized host memory functions.

## Dependencies
It depends on Google Benchmark sources under `LLVM_THIRD_PARTY_DIR`, LLVM Support and TargetParser, thread libraries, libc memory entrypoint targets, benchmark source files, and the `cpu_supports()` helper from CPU-feature detection.

## Integration Points
The targets connect libc memory-function implementations with both custom JSON-producing benchmarks and Google Benchmark throughput measurements.

## Risks
Benchmarks are excluded from all by default and require explicit enablement. Per-implementation executables are skipped if host CPU features do not satisfy target requirements. The external Google Benchmark build hardcodes release/static settings.

## Test/Build Signals
CMake target creation, successful external project build, passing utility gtests, and runnable memory benchmark executables are the main signals.
