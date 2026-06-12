# Research: sources/gcc/libiberty/xmemdup.c

## Purpose
Duplicates an arbitrary memory region using libiberty's fail-fast allocation policy.

## Important APIs/Data Structures
Public API: `void *xmemdup (const void *input, size_t copy_size, size_t alloc_size)`.

## Control Flow
The function allocates `alloc_size` bytes with `xmalloc`, zero-fills the tail when `alloc_size > copy_size`, copies `copy_size` bytes from `input` into the new buffer with `memcpy`, and returns the result.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, `sys/types.h`, and a string header for `memcpy`/`memset`.

## Integration Points
This is the binary-data sibling of `xstrdup` and `xstrndup`, intended for callers that want an owned copy and optional zero-padded slack.

## Risks
The API trusts callers to ensure `copy_size <= alloc_size`; otherwise the zero-fill branch is skipped and `memcpy` still copies `copy_size` bytes into a possibly smaller allocation. Allocation failure is fatal via `xmalloc`.

## Test/Build Signals
No direct tests are listed. The function is small and policy-driven rather than algorithmically complex.
