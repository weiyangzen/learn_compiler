# Research: sources/llvm-project/libcxx/src/support/ibm/xlocale_zos.cpp

## Purpose
Implements z/OS xlocale compatibility functions using process-global `setlocale` and libc++ locale handle storage.

## Important APIs/Data Structures
Exports C functions `newlocale`, `freelocale`, and `uselocale`. The key data structure is `locale_struct`, containing category locale strings and a category mask.

## Control Flow
`newlocale` records the current locale, validates requested categories, creates or merges a locale object, updates category strings, deletes a supplied base, and restores the old locale. `uselocale` applies categories, rolls back on error, and returns a snapshot of the previous locale.

## Dependencies
Uses libc++ assertions, `__support/ibm/xlocale.h`, `<sstream>`, and `<vector>`.

## Integration Points
Supports libc++ locale-aware code on z/OS platforms needing POSIX-style locale handles.

## Risks
Because it uses process-global `setlocale`, thread-local semantics are approximate. Base deletion, comma-separated locale parsing, and category indexes are sensitive.

## Test/Build Signals
Signals include z/OS builds, valid and invalid locale creation, category-specific locale switching, `freelocale`, and comma-list locale snapshots.
