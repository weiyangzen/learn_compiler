# Research: sources/linux/include/linux/page_owner.h

## Purpose
Declares page owner tracking hooks that record allocation stack/context and expose ownership information for debugging leaks and fragmentation.

## Important APIs/data structures
APIs include reset/set/split/copy owner hooks, migration-reason updates, dumping owner data, and allocation/free stack save helpers. Many wrappers become no-ops when page owner tracking is disabled.

## Control flow
Allocator paths call set/reset hooks on allocation and free, split hooks when higher-order pages divide, copy hooks during migration, and dump hooks when diagnostics request page ownership.

## Dependencies
Depends on page extension storage, stack depot/trace capture, allocation context, migration reasons, and `CONFIG_PAGE_OWNER`.

## Integration points
Integrates page allocator diagnostics with debugfs/reporting paths and migration/compaction debugging.

## Risks
Tracking adds overhead and relies on every allocation/free transition calling the hooks consistently. Missing reset or split handling can report stale owners.

## Test/build signals
Build signals are no-op wrapper coverage when disabled and real hook linkage when enabled. Runtime signals include meaningful page owner dumps and balanced owner state after free/migration/split.
