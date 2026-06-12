# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/report_test.cpp

## Purpose
This death-test file validates Scudo error-reporting helpers and their diagnostic text for checks, generic allocator errors, C API specific errors, chunk header corruption, and platform mapping failures.

## Important APIs/Data Structures
The tests call `CHECK_*` macros and reporting functions including `reportError`, `reportInvalidFlag`, `reportHeaderCorruption`, `reportSanityCheckError`, `reportAlignmentTooBig`, `reportAllocationSizeTooBig`, `reportOutOfMemory`, `reportInvalidChunkState`, `reportMisalignedPointer`, `reportDeallocTypeMismatch`, `reportDeleteSizeMismatch`, `reportDeleteAlignmentMismatch`, `reportAlignmentNotPowerOfTwo`, `reportCallocOverflow`, `reportReallocarrayOverflow`, `reportInvalidPosixMemalignAlignment`, `reportPvallocOverflow`, and `reportInvalidAlignedAllocAlignment`. Header corruption uses `scudo::Chunk::PackedHeader`.

## Control Flow
Each test invokes reporting functions under `EXPECT_DEATH` and matches key substrings or regexes in the emitted Scudo error. The Linux/Trusty/Android section sets `errno = ENOMEM` and checks `reportMapError`, `reportUnmapError`, and `reportProtectError` messages.

## Dependencies
The file includes `chunk.h`, `report.h`, the unit test shim, and conditionally `report_linux.h`, `<errno.h>`, and `<sys/mman.h>`.

## Integration Points
Allocator and wrapper tests depend on these report helpers for death conditions such as invalid chunk state, mismatch checks, overflow, and OS mapping failure. This file locks down user-visible diagnostic content and abort behavior.

## Risks
The tests are intentionally coupled to report wording and formatting, so benign message rewrites can break them. If `EXPECT_DEATH` is unavailable, the shim may make death checks weaker.

## Test/Build Signals
Passing tests indicate report helpers abort and include the expected context in their messages. Platform-specific map/protect reporting is covered when the relevant OS macros are enabled.
