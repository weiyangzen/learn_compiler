# Research: sources/linux/tools/lib/api/fd/array.c

## Purpose
This file implements `fdarray`, a small dynamically growable wrapper around `struct pollfd` arrays with synchronized per-entry private metadata. It supports adding, duplicating, polling, filtering, and printing file descriptor sets.

## Important APIs/Data Structures
- `struct fdarray` contains `nr`, `nr_alloc`, `nr_autogrow`, `entries`, and `priv` arrays.
- `struct pollfd` entries store descriptor/event state.
- Per-entry `priv` records store either an integer index or pointer plus flags.
- Functions: `fdarray__init`, `fdarray__grow`, `fdarray__new`, `fdarray__exit`, `fdarray__delete`, `fdarray__add`, `fdarray__dup_entry_from`, `fdarray__filter`, `fdarray__poll`, and `fdarray__fprintf`.

## Control Flow
- Initialization zeros pointers/counters and records autogrow size.
- Growth reallocates `entries` and `priv`, zeros the newly allocated tail, and updates capacity.
- Add appends a descriptor, growing by `nr_autogrow` if full.
- Duplication copies an entry and its metadata from another fdarray.
- Filtering scans active entries, invokes an optional destructor for matching `revents`, clears removed entries, and returns the count of filterable active entries left.
- Polling delegates directly to `poll()`.

## Dependencies
- `array.h` for structure and declarations.
- libc allocation/string APIs, `poll(2)`, `errno`, and file descriptor headers.

## Integration Points
- Used by Linux tools that multiplex perf events or other descriptors while carrying tool-specific metadata.
- `fdarray_flag__nonfilterable` lets callers keep descriptors out of filtered active-count accounting.
- `fdarray__fprintf` supports diagnostics/debug output.

## Risks
- `fdarray__grow()` frees the newly reallocated `entries` pointer if `priv` realloc fails, which can free the original entries allocation and leave `fda->entries` dangling because `realloc()` may have returned the same pointer.
- Autogrow of zero can cause `fdarray__add()` to call growth with zero and then write past capacity.
- Filtering clears entries but does not compact arrays or close descriptors unless the caller-supplied destructor does so.
- No bounds checks on callers mutating `fda->priv[N]` outside valid `nr` range.

## Test/Build Signals
- Build signal: compiles into libapi's fd object set.
- Unit tests should cover growth success/failure, zero autogrow behavior, duplicate metadata preservation, filter destructor invocation, and `poll()` event handling.
- Runtime failure paths return negative errno values such as `-ENOMEM` and `-EINVAL`.
