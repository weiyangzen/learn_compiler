# Research: sources/llvm-project/lldb/source/API/SBReproducer.cpp

## Purpose
`SBReproducer.cpp` preserves the public reproducer API surface after reproducer capture/replay functionality has been removed.

## Important APIs/data structures
`SBReplayOptions` has default copy/assignment/destruction plus setters/getters for verify and version checking. `SBReproducer` exposes `Capture`, `PassiveReplay`, `Replay`, `Finalize`, `Generate`, `SetAutoGenerate`, `GetPath`, and `SetWorkingDirectory`.

## Control flow
All option setters instrument but store nothing; getters return false. All reproducer operations return fixed removal messages, false, or no-op. There is no persistent state.

## Dependencies
The file depends only on `SBReproducer.h`, instrumentation, and LLDB namespaces.

## Integration points
This implementation maintains ABI/source compatibility for clients that still call reproducer APIs while making clear that the feature is removed.

## Risks
Clients expecting real capture or replay functionality will receive fixed failure/removal results. Option setters are intentionally inert, so no configuration survives.

## Test/build signals
Tests should assert stable removal messages and false/no-op behavior. Build signals are limited to public header/API signature changes.
