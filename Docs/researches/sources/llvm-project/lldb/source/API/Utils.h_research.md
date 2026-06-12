# Research: sources/llvm-project/lldb/source/API/Utils.h

## Purpose

`Utils.h` provides small API-layer utility helpers for cloning smart pointers. It centralizes deep-copy behavior for nullable `std::unique_ptr` and `std::shared_ptr` objects.

## Important APIs and Data Structures

- `template <typename T> std::unique_ptr<T> clone(const std::unique_ptr<T> &src)` returns `std::make_unique<T>(*src)` when non-null.
- `template <typename T> std::shared_ptr<T> clone(const std::shared_ptr<T> &src)` returns `std::make_shared<T>(*src)` when non-null.

## Control Flow

Each helper checks for a non-null source pointer, copy-constructs a new pointee, and otherwise returns null. There is no runtime state.

## Dependencies

The header depends on `<memory>` and includes `llvm/ADT/STLExtras.h`, though the shown helpers use only standard smart pointers.

## Integration Points

API implementation files use these helpers for PIMPL-style copy construction and assignment, including `SBWatchpointOptions.cpp`.

## Risks

The pointee type must be copy-constructible. The helpers perform deep copies of the pointee but do not preserve shared ownership identity; this is correct for option objects but could be surprising if used for identity-bearing state.

## Test/Build Signals

Build signals include template instantiation for copyable implementation types. Runtime signals include option wrapper copy/assignment tests proving that mutations on a copy do not affect the source.
