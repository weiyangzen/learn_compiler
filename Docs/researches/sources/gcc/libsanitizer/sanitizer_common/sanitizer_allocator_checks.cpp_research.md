# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_checks.cpp

## Purpose
This tiny translation unit isolates the `errno`-setting helper used by allocator validation code. Its main value is avoiding `errno.h` inclusion conflicts in the heavily reused allocator-check header.

## Important APIs/data structures
- `SetErrnoToENOMEM()` is the only symbol defined here.

## Control flow
The function performs a direct assignment from the sanitizer abstraction `errno_ENOMEM` to `errno`. There is no branching or complex state.

## Dependencies
It includes `sanitizer_errno.h`.

## Integration points
`sanitizer_allocator_checks.h` calls this function from `SetErrnoOnNull`. That makes this file part of the allocator front-end behavior used by multiple sanitizer allocators without dragging `errno` declarations into every includer.

## Risks
The implementation is minimal, so the main risk is platform portability: `sanitizer_errno.h` must keep `errno` and `errno_ENOMEM` consistent with the target libc view.

## Test/build signals
The file is explicitly listed in the sanitizer-common Makefiles. Practical tests should verify that null-return paths set `errno` correctly when allocator policies are configured to return null instead of dying.
