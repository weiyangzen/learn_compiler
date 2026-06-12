# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingUtil.h

## Purpose
This internal utility header declares portability helpers used by instrprof and gcov runtime sources.

## Important APIs/Data Structures
It declares directory creation and mode APIs, lock APIs, `lprofOpenFileEx`, `ManagedMemory` with `MS_INVALID`, `MS_MMAP`, and `MS_MALLOC`, file-content buffer APIs, GCOV path-prefix helpers, host-name lookup, pointer fetch-add fallback, signal suspend/restore helpers, rounding helpers, memory page release, and `lprofAtExit`.

## Control Flow
The header itself has no runtime flow. It defines inline rounding helpers and platform stubs for Orbis where environment and process functions are unavailable.

## Dependencies
It includes integer, size, and stdio headers. On Orbis it includes sys types and supplies local stubs. Implementations are in `InstrProfilingUtil.c`.

## Integration Points
This header is included by profile file writing, gcov writing, and the port header’s atomics fallback path. It is the shared contract for filesystem and OS helper behavior.

## Risks
The helper declarations expose platform-specific behavior through generic names. Mismatches between compile-time feature macros and implementation availability can cause link failures or unsafe no-op fallbacks.

## Test/Build Signals
Compilation validates declaration compatibility. Runtime validation comes through profile output paths, lock behavior, mmap/fread profile merging, and atexit profile dumping.
