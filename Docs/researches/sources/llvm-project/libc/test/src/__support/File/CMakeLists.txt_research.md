# Research: sources/llvm-project/libc/test/src/__support/File/CMakeLists.txt

## Purpose
This CMake file wires libc support file tests into the `libc-support-tests` suite when the target has a mutex implementation and is not GPU-only. It defines tests for the platform-independent `File` class, platform file implementation, and optional standard stream objects.

## Important APIs/Data Structures
The main build API is `add_libc_test`. Targets include `file_test`, `platform_file_test`, and intended platform stream tests for `platform_stdout`, `platform_stdin`, and `platform_stderr`. Dependencies reference `libc.src.__support.File.file`, `platform_file`, `CPP.new`, `error_or`, stdio headers, errno, wchar macros, and memory helpers.

## Control Flow
The file first returns early if mutex support is unavailable or the target OS is GPU. It then adds `file_test` and `platform_file_test`. A variable named `platform_stream_targets` is set to the three stream target names, then a `foreach` iterates `platform_file_targets` and adds hermetic stream tests when matching support targets exist. Finally it adds the `testdata` subdirectory.

## Dependencies
It depends on CMake variables and target existence such as `libc.src.__support.threads.mutex`, `LIBC_TARGET_OS_IS_GPU`, and support library targets under `libc.src.__support.File.*`.

## Integration Points
This file is the build bridge between the support `File` implementation and its unit tests. The generated `APPEND_LIBC_TEST` paths used by platform tests rely on this directory and its `testdata` subdirectory.

## Risks
There is a suspicious mismatch: `set(platform_stream_targets ...)` is followed by `foreach(target IN LISTS platform_file_targets)`. If `platform_file_targets` is not defined externally, stream smoke tests may not be registered. The early return also means file support test coverage silently disappears on GPU or no-mutex configurations.

## Test/Build Signals
Successful configuration registers file and platform-file tests in `libc-support-tests`. Presence or absence of the stream smoke tests should be checked in generated build targets because of the variable-name mismatch.
