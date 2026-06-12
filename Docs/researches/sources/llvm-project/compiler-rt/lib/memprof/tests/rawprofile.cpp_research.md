# Research: sources/llvm-project/compiler-rt/lib/memprof/tests/rawprofile.cpp

## Purpose
Tests MemProf raw-profile serialization layout and contents using synthetic loaded-module, stack-depot, and `MemInfoBlock` data.

## Important APIs/Data Structures
Uses `__memprof::MIBMapTy`, `SerializeToRawProfile`, `InsertOrMerge`, `llvm::memprof::MemInfoBlock`, sanitizer `LoadedModule`, `ArrayRef`, `StackTrace`, and `StackDepotPut`. Local helpers are `PopulateFakeMap` for creating stack IDs and `Read<T>` for aligned sequential decoding from the serialized buffer.

## Control Flow
The `MemProf.Basic` test constructs one fake executable module with a build id, creates two fake stack traces and MIB entries, serializes the map, then validates header magic/version/offsets/total size, segment bytes, MIB count and selected fields, and stack section IDs and PCs. Expected byte arrays encode the little-endian wire layout.

## Dependencies
Depends on MemProf raw-profile implementation, profile constants from `MemProfData.inc`, sanitizer_common stack depot/procmaps/stacktrace utilities, and gtest/gmock.

## Integration Points
Directly validates `memprof_rawprofile.cpp` output consumed by external profile readers. It also exercises stack depot integration because serialized stack IDs come from sanitizer_common.

## Risks
The test is intentionally layout-sensitive and little-endian byte-oriented. It checks selected `MemInfoBlock` fields and offsets, not every serialized field. Allocation ownership for `SerializeToRawProfile` output is not the focus of this test.

## Test/Build Signals
Pass/fail signal is `MemProf.Basic`. The hard-coded section offsets and sizes serve as regression signals for raw profile ABI changes.
