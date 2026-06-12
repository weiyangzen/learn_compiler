# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_dlsym.h

## Purpose

This header provides `DlSymAllocator`, a small allocator adapter used during sanitizer initialization when `dlsym` can re-enter allocation before the normal sanitizer runtime is fully initialized. It routes these early allocations through the sanitizer internal allocator and lets a tool-specific `Details` policy observe allocation and free events.

## Important APIs/Data Structures

`DlSymAllocator<Details>` is a template with static methods: `Use`, `PointerIsMine`, `Allocate`, `Callocate`, `Free`, `Realloc`, `ReallocArray`, and `GetSize`. The `Details` parameter must provide `UseImpl`, `OnAllocate`, and `OnFree`; the template also defines no-op fallback methods with the same observer names.

## Control Flow

`Use` and `PointerIsMine` both short-circuit on Fuchsia, then call into `Details::UseImpl` or `internal_allocator()->FromPrimary`. Allocation paths call `InternalAlloc` or `InternalCalloc`, verify the result came from the internal primary allocator, notify `Details::OnAllocate`, and return the pointer. `Realloc` handles null and zero-size cases, copies `Min(new_size, old_size)` bytes to a new allocation, and frees the old pointer. `ReallocArray` checks multiplication overflow before delegating to `Realloc`.

## Dependencies

The file depends on `sanitizer_allocator_internal.h` for `InternalAlloc`, `InternalCalloc`, `InternalFree`, and `internal_allocator`; `sanitizer_allocator_checks.h` for overflow checking; and `sanitizer_internal_defs.h` for sanitizer types, platform macros, and checks.

## Integration Points

It integrates with sanitizer interceptors that need a minimal allocator during `dlsym` setup. The internal allocator is the backing store, while `Details` connects this generic adapter to specific sanitizer runtime state or bookkeeping.

## Risks

The adapter assumes every allocation it manages comes from the internal primary allocator and uses `CHECK` to enforce that. Reallocating a pointer not owned by this allocator is fatal. `ReallocArray` uses a hard `CHECK` for overflow rather than returning null, matching sanitizer fatal-error behavior but making it unsuitable as a general libc-compatible implementation.

## Test/Build Signals

This header is compiled only through sanitizer runtime users. Useful signals are compiler-rt sanitizer builds, allocator interceptor tests that exercise initialization-time `dlsym`, and platform coverage for the Fuchsia disabled path.
