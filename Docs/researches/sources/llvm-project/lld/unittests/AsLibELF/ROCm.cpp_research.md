# Research: sources/llvm-project/lld/unittests/AsLibELF/ROCm.cpp

## Purpose
This unit-test source validates LLD-as-library behavior for the driver set linked into this test binary. Visible test cases: AsLib.ROCm.

## Important APIs/Data Structures
- Registered drivers via `LLD_HAS_DRIVER`: `elf`.
- Local helper functions: `expand`, `lldInvoke`, `runLinker`.
- The tests call `lld::lldMain` and inspect `lld::Result.retCode` plus `lld::Result.canRunAgain`.

## Control Flow
- Build a target-flavor argument vector, invoke `lld::lldMain`, then assert success/failure and whether the linker can be called again.
- ROCm coverage creates temporary shared-object outputs around repeated ELF links.

## Dependencies
- Includes: `lld/Common/Driver.h`, `llvm/ADT/SmallString.h`, `llvm/Support/FileSystem.h`, `llvm/Support/FileUtilities.h`, `llvm/Support/Path.h`, `gmock/gmock.h`, `algorithm`.
- Depends on gmock/gtest registration and lld driver libraries named in the adjacent CMake file.

## Integration Points
- Covers embedding LLD as a library rather than launching the `lld` executable.
- Protects global-state cleanup by requiring `canRunAgain` after calls.

## Risks
- Expectations are sensitive to which driver libraries the unit-test executable links.
- Default MinGW-vs-ELF configuration changes can alter valid `ld.lld` dispatch behavior.

## Test/Build Signals
- Built through `add_lld_unittests` targets in the AsLib CMake files.
- Unit tests declared: AsLib.ROCm.
