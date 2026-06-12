# Research: sources/gcc/libstdc++-v3/src/c++11/locale_init.cc

## Purpose
This file bootstraps the classic `"C"` locale singleton and the global locale state for libstdc++. It also defines the facet-category tables and allocates in-place storage for all classic locale facets and caches.

## Important APIs/Data Structures
Important pieces include `get_locale_mutex`, the static raw storage buffers for `locale::_Impl`, `locale`, names, facets, caches, and classic facet instances, plus `locale::locale()`, `locale::global`, `locale::classic`, `_S_initialize_once`, `_S_initialize`, and the category ID tables such as `_S_id_ctype` and `_S_facet_categories`. The classic `_Impl` constructor populates all standard facets and stores cache pointers for `numpunct`, `moneypunct`, and `__timepunct`.

## Control Flow
Initialization is one-time: `_S_initialize` dispatches to `_S_initialize_once` via `__gthread_once` when threads are enabled, or directly otherwise. `_S_initialize_once` placement-news the classic `_Impl`, points `_S_global` at it, and constructs the classic locale object; `locale::global` later swaps the global implementation under a mutex and adjusts reference counts.

## Dependencies
The file includes locale, C locale, classification, wide-character, and concurrency headers, and it conditionally exposes old-ABI facet IDs when dual ABI is enabled. It depends on raw placement-new into statically allocated aligned buffers and on many facet constructors from the locale subsystem.

## Integration Points
This is the root of locale availability for the library. Any default-constructed locale, global locale mutation, or classic-facet lookup depends on the state set up here.

## Risks
Static initialization and reference-count correctness are the main hazards because the code deliberately avoids normal dynamic lifetime management. The file also has to keep the facet ID tables and the hand-built classic facet array consistent with the rest of the locale subsystem.

## Test/Build Signals
Important validation includes thread-safe one-time initialization, `locale::classic()`, `locale::global()` replacement and rollback behavior, and correct presence of classic caches/facets across all standard categories.
