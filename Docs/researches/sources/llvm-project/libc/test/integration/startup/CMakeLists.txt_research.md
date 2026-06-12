# Research: sources/llvm-project/libc/test/integration/startup/CMakeLists.txt

## Purpose
Defines a special startup-test CMake helper and dispatches to OS-specific startup integration tests.

## Important APIs/data structures
Introduces `add_startup_test(target_name)` with parsed `SRC`, `DEPENDS`, `ARGS`, and `ENV` arguments, plus target-name and dependency helpers.

## Control flow
The function creates an executable, configures include paths, resolves dependencies to object files, links them with `-nostdlib`, adds a post-build run command, and attaches the target to `libc_startup_tests`. The file then adds an OS subdirectory if present.

## Dependencies
Depends on libc CMake helper functions such as `get_fq_target_name`, `get_fq_deps_list`, and `get_object_files_for_test`.

## Integration points
Allows startup tests to run binaries linked without the host C runtime.

## Risks
The function assumes a POSIX/Unix-like host and has special casing because normal libc unit-test rules are not yet sufficient.

## Test/build signals
Successful configuration creates startup test executables and post-build execution commands for the selected target OS.
