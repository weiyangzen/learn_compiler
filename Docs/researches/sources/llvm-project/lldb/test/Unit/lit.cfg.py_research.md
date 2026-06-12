# Research: sources/llvm-project/lldb/test/Unit/lit.cfg.py

## Purpose

`lit.cfg.py` configures the LLDB unit test suite for lit. It points lit at built GoogleTest binaries, prepares runtime environment variables, and enables sanitizer runtime settings for unit tests.

## Important APIs and Data Structures

- `config.name = "lldb-unit"` names the suite.
- `config.suffixes = []` disables source-file test discovery; GoogleTest handles binary discovery.
- `config.test_source_root` and `config.test_exec_root` both point to `config.lldb_obj_root/unittests`.
- `llvm_config.with_system_environment` and `llvm_config.with_environment` propagate and extend environment variables.
- `lit.formats.GoogleTest(config.llvm_build_mode, "Tests")` configures GoogleTest execution.

## Control Flow

The script imports lit and LLVM helpers, names the suite, and sets both test roots to the build-tree `unittests` directory. It imports selected host environment variables and appends the directory of the running Python executable to `PATH`, which is important for Windows DLL lookup. It also sets `PYTHONHOME` to `config.python_root_dir`. If LLVM was built with sanitizers, it adds ASan, TSan, and malloc-zone settings. Finally, it chooses the GoogleTest lit format.

## Dependencies

The file depends on LLDB's generated unit-test site configuration for `lldb_obj_root`, `llvm_build_mode`, `python_root_dir`, and `llvm_use_sanitizer`. It also depends on lit's GoogleTest format and built unit test executables whose test names conventionally contain `Tests`.

## Integration Points

This file is loaded by the site configuration generated from `test/Unit/CMakeLists.txt`. It integrates LLDB unit test binaries with `check-lldb-unit` and ensures Python-linked test executables can run in the build environment.

## Risks

Python path handling is a frequent source of platform failures, especially on Windows where `python.dll` may not be on the system PATH. Empty suffixes are correct for GoogleTest discovery, but they also mean misplaced source-style tests will be invisible. Sanitizer options are global to the suite and can alter behavior of tests that inspect allocator or thread-failure semantics.

## Test and Build Signals

Signals include lit reporting suite name `lldb-unit`, discovery of GoogleTest test cases from binaries under `unittests`, successful Python-linked unit binaries, and expected sanitizer behavior when `llvm_use_sanitizer` is enabled.
