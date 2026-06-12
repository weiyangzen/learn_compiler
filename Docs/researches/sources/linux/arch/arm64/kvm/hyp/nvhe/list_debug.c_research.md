# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/list_debug.c

## Purpose
This file brings minimal list corruption diagnostics into the nVHE environment so core EL2 allocators and metadata structures can validate Linux `list_head` invariants without pulling in the full generic debug implementation.

## Important APIs/data structures
- `NVHE_CHECK_DATA_CORRUPTION()` wraps `BUG()` or `WARN_ON(1)` depending on `CONFIG_BUG_ON_DATA_CORRUPTION`.
- `__list_add_valid_or_report()` validates `prev/next` adjacency and self-insertion for list insertion.
- `__list_del_entry_valid_or_report()` validates poison markers and neighbor links before deletion.

## Control flow
- Both exported helpers perform a short sequence of predicate checks and return `false` on corruption, leaving the caller to decide how to react.
- The macro reports corruption immediately as a warning or bug before returning the boolean status.

## Dependencies
- Uses Linux list primitives and poison constants from `<linux/list.h>`.
- Expected by code such as `page_alloc.c`, which stores free-list nodes inside free pages and therefore benefits from list invariant checks even in EL2.

## Integration points
- The nVHE buddy allocator and any other EL2 list users rely on these functions when list debugging is enabled in the kernel configuration.
- Keeping the predicates aligned with `lib/list_debug.c` preserves semantic parity with normal-kernel debugging expectations.

## Risks
- The checks are intentionally narrow; they catch common structural corruption but not every misuse pattern.
- In non-BUG configurations the hypervisor continues after warning, so downstream damage may still occur.

## Test/build signals
- Behavior changes materially with `CONFIG_BUG_ON_DATA_CORRUPTION`.
- The comment explicitly states the predicates are mirrored from `lib/list_debug.c`, which is the maintenance signal for keeping EL2 behavior in sync with the core kernel.
