# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/fuchsia.h

## Purpose
`fuchsia.h` declares Fuchsia-specific mapping state needed by Scudo’s platform memory APIs.

## Important APIs/data structures
Under `SCUDO_FUCHSIA`, it defines `MapPlatformData` with `zx_handle_t Vmar`, `zx_handle_t Vmo`, `uintptr_t VmarBase`, and `uint64_t VmoSize`.

## Control flow
The header has no runtime flow. Platform code zero-initializes this structure and uses `ZX_HANDLE_INVALID == 0` assumptions in `fuchsia.cpp`.

## Dependencies
It includes `platform.h`, `<stdint.h>`, and Zircon types. It is compiled only for Fuchsia.

## Integration points
`common.h` includes this header so the generic `map`, `unmap`, permission, and release APIs can accept `MapPlatformData *`. `MemMapDefault` stores a copy of this structure when using legacy mapping paths.

## Risks
Incorrect initialization or copying of handle fields can cause double-close, leaks, or operations on the wrong VMAR/VMO. The structure is platform-only and must not be assumed available outside `SCUDO_FUCHSIA`.

## Test/build signals
Fuchsia builds validate type availability. Mapping tests that reserve, resize, protect, release, and unmap memory validate field semantics.
