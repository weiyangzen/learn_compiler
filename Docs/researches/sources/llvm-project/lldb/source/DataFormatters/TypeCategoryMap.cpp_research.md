# Research: sources/llvm-project/lldb/source/DataFormatters/TypeCategoryMap.cpp

## Purpose
`TypeCategoryMap.cpp` implements the registry and priority order for LLDB formatter categories. It owns all named `TypeCategoryImpl` objects, tracks the active-category list, and performs ordered lookup across enabled categories.

## Important APIs/Data Structures
- `TypeCategoryMap` stores `m_map` from `ConstString` category name to `TypeCategoryImplSP` and `m_active_categories` as an ordered list.
- `Add`, `Delete`, `Clear`, `Get`, and `GetAtIndex` manage registry membership.
- `Enable` and `Disable` overloads operate either by name or by category shared pointer.
- `EnableAllCategories` and `DisableAllCategories` preserve/record last enabled positions.
- `Get<ImplSP>(FormattersMatchData &, ImplSP &)` is explicitly instantiated for formats, summaries, and synthetic children.
- `ForEach` iterates enabled categories first in priority order, then disabled categories.

## Control Flow
Construction creates and enables the built-in `default` category. Add/delete/clear mutate `m_map` under `m_map_mutex` and notify the listener after releasing the mutex to avoid lock-order deadlocks. Enabling inserts a category at the requested position, marks it enabled, and records the position on the category. Formatter lookup logs candidate type matches, then walks `m_active_categories` in order and returns the first category that can produce the requested formatter kind.

## Dependencies
The file includes `TypeCategoryMap.h`, `FormatClasses.h`, and LLDB logging utilities. It depends on `TypeCategoryImpl`, `FormattersMatchData`, `FormattersMatchCandidate`, `LLDBLog::DataFormatters`, and LLVM algorithms such as `llvm::find_if`.

## Integration Points
This map is the priority layer used by `FormatManager` and ultimately by `ValueObject` formatting. User commands that enable, disable, delete, or list categories interact with this registry. Language-category setup code can also add categories and rely on `ForEach` ordering for display and lookup.

## Risks
Duplicate enabling can insert the same shared category more than once if callers do not disable first. Lock ordering is explicitly sensitive: listener notification is intentionally outside the mutex in several paths. The `EnableAllCategories` position-restoration logic is position based and can behave unexpectedly if saved positions exceed the current category count. Lookup returns the first active match, so order regressions change user-visible formatter selection.

## Test/Build Signals
This source builds with the data formatter component. Strong tests are formatter category ordering tests, enable-all/disable-all round trips, deletion of enabled categories, and logging-backed lookup tests that verify category priority. Deadlock-sensitive behavior is best covered by command-level tests that mutate categories while language formatter caches are active.
