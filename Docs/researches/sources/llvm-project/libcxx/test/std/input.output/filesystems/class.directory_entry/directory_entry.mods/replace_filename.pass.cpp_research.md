# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_entry/directory_entry.mods/replace_filename.pass.cpp

## Purpose
Validates `std::filesystem::directory_entry::replace_filename`, including the throwing and `error_code` overloads, path rewriting, refresh side effects, and error propagation when the replacement path cannot be fully observed.

## Important APIs/Data Structures
`std::filesystem::directory_entry`, `std::filesystem::path`, `replace_filename(path const&)`, `replace_filename(path const&, error_code&)`, `path()`, cached observers such as `file_size()`, `is_symlink()`, `is_regular_file()`, plus test helpers `scoped_test_env`, `static_test_env`, `GetTestEC`, and `ErrorIs`.

## Control Flow
The test first checks signatures and return types, then performs pure path replacement on synthetic paths. It then uses real files and symlinks to prove replacement refreshes the entry cache, and finally removes directory permissions on supported platforms to verify that the `error_code` overload reports permission failures without throwing.

## Dependencies
Depends on `<filesystem>`, type traits, assertions, `test_macros.h`, and `filesystem_test_helper.h`; the run requires symlink creation and skips pre-C++17 modes.

## Integration Points
Covers the mutation boundary between `directory_entry` path storage and the filesystem status cache used by later observers. It also ties into libc++ platform feature macros for permission behavior and symlink support.

## Risks
Incorrect refresh behavior can leave stale metadata after a filename change. Permission-denied cases are platform-sensitive, and Windows lacks the `perms::none` failure mode used by part of the test.

## Test/Build Signals
Runtime success means path replacement, cache refresh, symlink metadata, and `error_code` clearing/reporting match the standard and libc++ expectations. `REQUIRES: can-create-symlinks` and `UNSUPPORTED: c++03, c++11, c++14` are key lit signals.
