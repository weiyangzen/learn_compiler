# Research: sources/llvm-project/compiler-rt/lib/fuzzer/afl/afl_driver.cpp

## Purpose

`afl_driver.cpp` is a compatibility driver that lets AFL fuzz targets written for the libFuzzer interface. It runs `LLVMFuzzerTestOneInput()` in AFL persistent mode, supports direct repro execution on files, and provides environment-controlled stdout/stderr handling.

## Important APIs and Data Structures

- Target hooks: `LLVMFuzzerTestOneInput()` and optional weak `LLVMFuzzerInitialize()`.
- AFL hooks: `__afl_persistent_loop()` and `__afl_manual_init()`.
- Global input buffer: `AflInputBuf` with `kMaxAflInputSize = 1 << 20`.
- Environment controls: `AFL_DRIVER_DONT_DEFER`, `AFL_DRIVER_STDERR_DUPLICATE_FILENAME`, and `AFL_DRIVER_CLOSE_FD_MASK`.
- Helpers include `maybe_duplicate_stderr()`, `discard_output()`, `dup_and_close_stderr()`, `maybe_close_fd_mask()`, `ExecuteFilesOnyByOne()`, and a stub `LLVMFuzzerMutate()`.

## Control Flow

At startup the driver prints usage information, configures stderr/output behavior, calls optional initialization, and starts AFL's deferred forkserver unless disabled. If file arguments are provided, it reads and executes them one by one. Otherwise it warms coverage with a dummy input, enters `__afl_persistent_loop(N)`, reads stdin into a fixed buffer, copies each input to a freshly allocated buffer to preserve sanitizer overflow detection, calls the target, and periodically reports run counts.

## Dependencies

This standalone driver intentionally avoids libFuzzer headers. It depends on POSIX headers, AFL runtime symbols, C++ streams/vectors, and sanitizer report-fd hook availability.

## Integration Points

It bridges the libFuzzer C target API to AFL's in-process persistent mode. The build instructions in the file show linking with AFL's `afl-llvm-rt.o` and a target compiled with sanitizer coverage.

## Risks

The `LLVMFuzzerMutate()` stub asserts because AFL cannot provide libFuzzer's mutation service. Inputs larger than `kMaxAflInputSize` are truncated by the read buffer. Output descriptor manipulation must preserve sanitizer diagnostics when stderr is closed.

## Test and Build Signals

Signals include successful linking with AFL runtime symbols, AFL detecting persistent/deferred mode signatures, file-argument repro execution printing success, and fuzzing loops reading stdin inputs without leaking or suppressing sanitizer reports unintentionally.
