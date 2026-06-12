# Research: sources/llvm-project/libc/test/src/__support/OSUtil/CMakeLists.txt

## Purpose
This CMake file creates the `libc-osutil-tests` custom target and dispatches to OS-specific OSUtil tests.

## Important APIs/Data Structures
It uses `add_custom_target(libc-osutil-tests)` and `add_subdirectory(${LIBC_TARGET_OS})` when an OS-named subdirectory exists.

## Control Flow
After creating the custom target, it checks for a subdirectory matching `LIBC_TARGET_OS`. If present, that directory is added; otherwise no OSUtil tests are registered from here.

## Dependencies
It depends on the CMake variable `LIBC_TARGET_OS` and directory naming conventions under `OSUtil`.

## Integration Points
This is the top-level switchboard for OS-specific support tests, currently leading to Linux tests when the target OS directory exists.

## Risks
Unsupported or newly named OS targets silently get only the empty custom target. Misspelled or mismatched `LIBC_TARGET_OS` values can skip real tests without a configure failure.

## Test/Build Signals
Successful configuration always creates `libc-osutil-tests`; actual test content depends on OS subdirectory discovery.
