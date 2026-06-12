# Research: sources/linux/tools/lib/api/fd/array.h

## Purpose
This public header defines the `fdarray` abstraction used by libapi clients to manage pollable file descriptors plus per-entry metadata.

## Important APIs/Data Structures
- `struct fdarray`: descriptor count/capacity/autogrow, `struct pollfd *entries`, and `struct priv *priv` metadata.
- `struct priv`: union of `idx` or `ptr`, plus `flags`.
- `enum fdarray_flags`: default, nonfilterable, and non-perf-event flags.
- Public functions cover lifecycle, add/duplicate, poll, filter, grow, print, and capacity query.
- Inline `fdarray__available_entries()` returns `nr_alloc - nr`.

## Control Flow
- No implementation control flow except the inline capacity helper.
- Header comments document that users may mutate contents of `priv[N]` but must not replace the `priv` array itself.

## Dependencies
- Includes `<stdio.h>` for `FILE` in `fdarray__fprintf()`.
- Forward-declares `struct pollfd`; implementation includes `<poll.h>`.

## Integration Points
- Installed as `include/api/fd/array.h` by libapi.
- Lets higher-level tools share poll-array management without depending directly on perf internals.

## Risks
- Public structure fields invite direct mutation; callers can violate invariants such as synchronized `entries` and `priv` allocation.
- `fdarray__available_entries()` can return negative values if invariants are corrupted.
- Flag semantics are only partially enforced in implementation.

## Test/Build Signals
- Header consumers must include system headers only if they dereference `struct pollfd`; calling declarations alone does not require it.
- ABI-sensitive tests should check struct layout assumptions if external users persist or embed `struct fdarray`.
