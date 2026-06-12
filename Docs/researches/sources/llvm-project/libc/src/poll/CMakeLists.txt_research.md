# Research: sources/llvm-project/libc/src/poll/CMakeLists.txt

## Purpose
This CMake file selects an OS-specific `poll` implementation and exposes it as the generic `poll` entrypoint alias. In this subset, it is the dispatch layer that allows the public `src/poll/poll.h` declaration to resolve to the Linux implementation under `src/poll/linux/` when the target OS directory exists.

## Important APIs/Data Structures
Entrypoints registered or aliased: `poll`. The important CMake API is `add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/${LIBC_TARGET_OS})` guarded by an existence check, followed by `add_entrypoint_object(poll ALIAS DEPENDS .${LIBC_TARGET_OS}.poll)`. The key data is the `LIBC_TARGET_OS` variable, which forms both the subdirectory path and the dependency label for the target-specific entrypoint.

## Control Flow
CMake first checks whether a directory named by `${LIBC_TARGET_OS}` exists below `src/poll`. If it does, CMake adds that subdirectory so it can define an OS-specific `.poll` target. The file then declares a generic `poll` alias that depends on `.${LIBC_TARGET_OS}.poll`; this creates a stable top-level entrypoint name while leaving the concrete implementation to the selected OS directory.

## Dependencies
Build dependencies mentioned: `.${LIBC_TARGET_OS}.poll`. This dependency is not a source-level include; it is a CMake target relationship that requires the OS subdirectory to define the matching entrypoint object. In the listed files, `linux/CMakeLists.txt` provides that dependency by registering `poll.cpp` with `../poll.h` and syscall/type/errno support.

## Integration Points
This is the dispatch layer between the public poll entrypoint and the Linux implementation file in this subset. It integrates with `sources/llvm-project/libc/src/poll/linux/CMakeLists.txt`, which supplies the actual target, and with `sources/llvm-project/libc/src/poll/poll.h`, which supplies the implementation-layer function declaration consumed by the OS-specific source.

## Risks
If a target OS directory is absent or lacks `.poll`, the alias dependency will fail during configuration or build. The existence guard only controls `add_subdirectory`; it does not by itself provide a fallback implementation, so unsupported target OS values can still leave the alias unresolved. Another risk is naming drift between the alias dependency format and the child directory's entrypoint object name.

## Test/Build Signals
Build signal is CMake configuration for a target OS with a matching subdirectory and successful resolution of the `.poll` dependency. For Linux, the downstream runtime signal comes from `poll/linux/poll.cpp` tests covering syscall selection, timeout conversion, return counts, and errno translation.
