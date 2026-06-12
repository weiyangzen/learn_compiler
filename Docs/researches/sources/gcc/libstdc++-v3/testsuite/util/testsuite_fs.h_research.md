# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_fs.h

## Purpose
Collects filesystem-specific test helpers for path comparison, temporary non-existent path generation, scoped cleanup, and target capability detection across `std::filesystem` and `std::experimental::filesystem`.

## Important APIs/data structures
- Namespace alias `test_fs` selects `std::filesystem` in C++17 unless `USE_FILESYSTEM_TS` forces the TS namespace.
- `compare_paths(const test_fs::path&, const test_fs::path&)`: checks many path accessors plus iterator equality.
- `test_paths[]`: canned path strings used by path-behavior tests.
- `root_path()`: platform-specific root path helper.
- `nonexistent_path(std::string file = __builtin_FILE())`: generates a unique path name intended not to exist.
- `scoped_file`: RAII helper creating or adopting a file path and deleting it on destruction.
- `permissions_are_testable(bool)`: reports whether permission-sensitive tests are meaningful on the current platform/user.
- Macros `NO_SYMLINKS`, `NO_SPACE`, `NO_LAST_WRITE_TIME` advertise missing platform capabilities.

## Control flow
- `compare_paths` invokes a macro-expanded sequence of accessor comparisons and throws `filesystem_error` on the first mismatch.
- `nonexistent_path` derives a filename prefix from the caller, appends a random-starting monotonic counter, then either uses `mkstemp`+`unlink` or PID-based fallback logic to ensure uniqueness.
- `scoped_file` default-constructs by creating an empty file; destruction removes it if the stored path is nonempty.
- `permissions_are_testable` suppresses permission tests for effective UID 0 on non-MinGW targets and can print a skip message.

## Dependencies
- Filesystem headers from the standard library or experimental TS.
- Standard headers: `<algorithm>`, `<fstream>`, `<random>`, `<string>`, `<system_error>`, `<cstdio>`.
- POSIX headers/functions: `<unistd.h>`, optional `<stdlib.h>` for `mkstemp`.

## Integration points
- Used by filesystem path, directory, permissions, and timestamp tests throughout libstdc++.
- Capability macros let test sources compile out unsupported checks.
- `__builtin_FILE()` inclusion in generated names improves cleanup diagnostics by tagging temp paths with the originating test file.

## Risks
- Temporary-path generation is explicitly not secure; it is for tests only.
- Behavior differs significantly across POSIX, MinGW, and reduced-feature targets.
- Helper functions throw `filesystem_error`, so tests must structure failure handling appropriately.

## Test/build signals
- C++17-aware namespace switching shows the same helpers support both Filesystem TS and standard filesystem test variants.
- Compile-time capability macros indicate tests are expected to skip features on unsupported hosts rather than fail.
- Runtime file creation/unlinking means tests depend on writable temp locations and functioning host filesystem calls.
