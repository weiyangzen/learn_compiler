# Research: sources/llvm-project/libcxx/include/__memory/align.h

## Purpose
Implements `std::align`, adjusting a pointer and remaining space to satisfy an alignment and size request.

## Important APIs/Data Structures
Exports `std::align(size_t align, size_t size, void*& ptr, size_t& space)` inside an inline namespace.

## Control Flow
The function rounds the pointer address up to the requested alignment, computes padding, and returns `nullptr` if the requested object would not fit. On success it updates `ptr` and `space` and returns the aligned pointer.

## Dependencies
Uses `size_t` and integer address arithmetic via `<cstdint>`.

## Integration Points
Used by storage utilities and user code through `<memory>`.

## Risks
Alignment must be a valid power of two by contract; the implementation does not validate every bad caller input. Pointer-to-integer arithmetic must avoid overflow.

## Test/Build Signals
Test exact-fit, insufficient-space, already-aligned, misaligned, and large-alignment cases.
