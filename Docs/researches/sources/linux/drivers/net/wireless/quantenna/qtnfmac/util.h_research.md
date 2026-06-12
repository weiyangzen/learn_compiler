# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/util.h

## Purpose
`util.h` exposes qtnfmac utility helpers for station-list management and chip ID string conversion.

## Important APIs/data structures
- `qtnf_chipid_to_string()` returns a label for a Quantenna chip ID.
- Station list APIs: init, lookup by MAC, lookup by index, add, delete, and free.
- Inline helpers `qtnf_sta_list_size()` and `qtnf_sta_list_empty()` read the atomic size and list head state.

## Control flow
The header itself only defines two inline accessors. `qtnf_sta_list_size()` reads `list->size` atomically, and `qtnf_sta_list_empty()` calls `list_empty()` on the list head.

## Dependencies
The header includes `<linux/kernel.h>` and `core.h`. It depends on qtnfmac core definitions for station-list and VIF structures, plus kernel list and atomic APIs available from the included context.

## Integration points
- qtnfmac core/event/cfg80211 paths include this header when they need station tracking.
- `util.c` provides the non-inline implementations.
- Chip ID string conversion integrates with bus/hardware identification paths.

## Risks
- The inline `qtnf_sta_list_empty()` reads the list without synchronization; callers must obey the same locking rules as list mutation.
- Exposing raw node pointers means callers must not retain them across deletion or free.
- Size and list emptiness can disagree transiently if read concurrently without locking.

## Test/build signals
- Compile coverage verifies `core.h` supplies all referenced structs and fields.
- Runtime validation should exercise add/delete/free users under their intended locks.
- Static analysis can flag unsafe station-node lifetime or missing locking around list traversal.
