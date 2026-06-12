# Research: sources/linux/drivers/firmware/efi/libstub/intrinsics.c

## Purpose

This file supplies memory intrinsics for the EFI stub, including versions that can use EFI boot services before ExitBootServices and local fallbacks afterward. It keeps the stub independent of the full kernel C library and supports KASAN alias expectations.

## Important APIs/Data Structures

- `memcpy()` calls EFI `CopyMem` while boot services are available and falls back to overlap-safe `efistub_memmove()` afterward.
- `memmove` is an alias of `memcpy()` because the implementation is overlap-safe.
- `memset()` calls EFI `SetMem` before boot services are gone and `efistub_memset()` afterward.
- `memcmp()` is implemented locally.
- KASAN builds expose `__memcpy`, `__memmove`, and `__memset` aliases.

## Control Flow

Each public intrinsic checks the `efi_system_table->boottime` pointer to decide whether firmware boot services can still be called. The local memmove fallback copies forward or backward depending on overlap, while the memset fallback writes bytes directly. `memcmp()` performs a bytewise first-difference comparison.

## Dependencies

It depends on EFI system-table accessors, boot-service call wrappers, architecture string declarations, and the global `efi_system_table` symbol provided by the active stub path.

## Integration Points

All libstub code that uses normal C memory functions may bind to these definitions. This is especially important around the transition where boot services have been exited but cleanup or final handoff code still uses memory helpers.

## Risks

Calling firmware memory services after `boottime` has been cleared would be invalid, so the transition guard matters. Treating `memcpy` as overlap-safe is intentional here but differs from standard semantics. If `efi_system_table` is not initialized before use, even simple memory operations can fault.

## Test/Build Signals

Build signals include successful EFI stub linking without libc intrinsics. Runtime checks are broad: command-line copying, FDT updates, decompression output copies, and post-ExitBootServices handoff paths all implicitly exercise these functions.
