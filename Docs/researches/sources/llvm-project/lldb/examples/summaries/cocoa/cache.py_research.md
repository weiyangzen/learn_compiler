# Research: sources/llvm-project/lldb/examples/summaries/cocoa/cache.py

## Purpose
This helper provides a small cache abstraction for LLDB formatter code, with hit/miss accounting through the Cocoa metrics module.

## Important APIs and Data Structures
`Cache` owns a dictionary named `cache` and a `Metrics` object. Its main methods are `look_for_key`, `add_item`, and `get_value`.

## Control Flow
`look_for_key` checks dictionary membership and records a metric hit for cache hits or misses. `add_item` stores a value, optionally preserving an existing value when replacement is disallowed. `get_value` retrieves a value with a default.

## Dependencies
The file imports `lldb.formatters.metrics`. It otherwise uses normal Python dictionary semantics.

## Integration Points
Objective-C runtime detection uses caching to avoid repeatedly reading class and runtime metadata from the debuggee. Metrics emitted here can be printed by formatter diagnostics.

## Risks
Cache keys must be stable across process state changes. Stale cached runtime data can be incorrect after process restart, image reload, or architecture changes if the owning code does not recreate the cache.

## Test/Build Signals
Tests should cover hit/miss metric names, replacement behavior, default retrieval, and importability. Runtime validation is visible through repeated Cocoa summaries becoming faster without changing results.
