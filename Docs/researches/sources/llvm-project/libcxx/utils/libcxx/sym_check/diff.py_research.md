# Research: sources/llvm-project/libcxx/utils/libcxx/sym_check/diff.py

## Purpose
This module computes and reports differences between two libc++ ABI symbol lists.

## Important APIs and Data Structures
Symbols are dictionaries containing at least `name` and `type`, and often `size` or platform-specific fields. `added_symbols()`, `removed_symbols()`, `changed_symbols()`, `diff()`, and `report_diff()` form the public workflow. `_symbol_difference()` compares `(name, type)` pairs, while `_find_by_key()` looks up a symbol by name.

## Control Flow
`diff(old, new)` computes added, removed, and changed lists. Added and removed symbols are set differences over `(name, type)`. Changed symbols are found by matching names where full dictionaries differ. `report_diff()` formats additions, removals, and changes, optionally demangles names, and returns `(report, abi_break, is_different)`.

## Dependencies
It imports `libcxx.sym_check.util` for demangling. It otherwise uses Python built-ins.

## Integration Points
ABI checking scripts can load or extract symbols through `util`, call `diff()`, and present `report_diff()` output to developers or CI. The result flags distinguish any difference from ABI-breaking removals or changes.

## Risks
The added/removed comparison includes type, but `_find_by_key()` only matches by name for changes, so duplicate names with different types can be subtle. With `names_only=True`, changed symbols are not reported and ABI breakage only considers removals. Demangling depends on external `c++filt` behavior through `util`.

## Test/Build Signals
Unit-style signals are expected added/removed/changed tuples for crafted symbol lists. CI signals are stable ABI reports and non-breaking additions being separated from removals or changes.
