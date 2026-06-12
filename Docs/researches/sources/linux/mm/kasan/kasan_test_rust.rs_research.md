# Research: sources/linux/mm/kasan/kasan_test_rust.rs

## Purpose
`kasan_test_rust.rs` provides a minimal Rust helper used by the C KASAN KUnit suite to verify that Rust code is sanitized and KASAN can detect a Rust-origin use-after-free.

## Important APIs and Data Structures
The only exported symbol is `#[no_mangle] pub extern "C" fn kasan_test_rust_uaf() -> u8`. It uses `KVec<u8>` from the kernel Rust prelude, `GFP_KERNEL` allocation, and `core::ptr::addr_of_mut` to retain a raw pointer into vector storage.

## Control Flow
The function creates an empty `KVec<u8>`, pushes 4096 bytes, records a raw pointer to element 2048, drops the vector to free its backing allocation, and then deliberately dereferences the stale pointer in an `unsafe` block. The returned byte is irrelevant; the expected outcome is a KASAN report observed by the C test wrapper.

## Dependencies
The file depends on Rust kernel support, the kernel allocation API exposed through `KVec`, and KASAN instrumentation flags assigned in the KASAN Makefile. The C test declares and calls `kasan_test_rust_uaf()` only when `CONFIG_RUST` is available.

## Integration Points
`kasan_test_c.c` contains the `rust_uaf` test case that expects this function to trigger a KASAN report. The Makefile adds `kasan_test_rust.o` to `kasan_test-objs` under `CONFIG_RUST` and applies `RUSTFLAGS_KASAN`.

## Risks
This helper intentionally contains unsafe invalid memory access; it must remain test-only. If Rust sanitizer flags are not applied, the C KUnit test may fail because no report is produced. If allocation or vector indexing behavior changes, the pointer must still reference freed heap memory rather than stack or inline storage.

## Test and Build Signals
Build requires `CONFIG_RUST` and `CONFIG_KASAN_KUNIT_TEST`. The direct runtime signal is the `rust_uaf` KUnit case in the `kasan` suite producing an expected KASAN report.
