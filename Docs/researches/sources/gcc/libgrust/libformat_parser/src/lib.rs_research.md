# Research: sources/gcc/libgrust/libformat_parser/src/lib.rs

## Purpose
FFI wrapper crate that converts `generic_format_parser` output into C-compatible enums and structs, and exposes allocation helpers for non-Rust consumers.

## Important APIs/Data Structures
Introduces FFI containers like `FFIVec`, `FFIOpt`, `RustHamster`, mirrored parser data types in `ffi`, the Rust helper module `rust`, and exported functions `collect_pieces`, `clone_pieces`, `rust_ffi_alloc`, and `rust_ffi_dealloc`.

## Control Flow
The Rust helper converts parser mode, collects `Piece` values from `Parser`, maps them into FFI representations, leaks vector ownership into `FFIVec`, and provides C ABI allocation helpers using a local `LayoutExt::repeat_x` shim.

## Dependencies
Depends on `generic_format_parser`, `std::alloc::Layout`, standard memory primitives, and C ABI layout guarantees via `repr(C)` and `repr(u8)`.

## Integration Points
Integrates directly with GCC’s C++ side by packaging parser results and memory ownership in a form the bridge can clone, inspect, and later free.

## Risks
Memory ownership is the dominant risk: `Vec::from_raw_parts`, explicit leaking, and comments about boxed arguments show the ABI contract is still fragile and prone to leaks or double-frees if consumers mis-handle the data.

## Test/Build Signals
Build signals are the exported `no_mangle` C ABI functions and the staticlib crate type; there are no inline tests, and several comments explicitly mark unfinished ABI work.
