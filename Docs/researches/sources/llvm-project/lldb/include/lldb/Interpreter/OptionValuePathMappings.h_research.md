# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValuePathMappings.h

## Purpose
Declares an aggregate option value for source/path remapping lists.

## Important APIs/Data Structures
`OptionValuePathMappings` stores a `PathMappingList` plus a `m_notify_changes` policy, reports `eTypePathMap`, implements dump, JSON, parsing, clear, aggregate status, and current-value accessors.

## Control Flow
Parsing updates the mapping list according to variable-set operations. Clear removes mappings and optionally notifies through `PathMappingList` depending on construction policy. Consumers retrieve the live `PathMappingList` reference for source remapping.

## Dependencies
Depends on `OptionValue.h` and `Target/PathMappingList.h`.

## Integration Points
Integrated by target/source-map settings and any subsystem that rewrites paths from debug info to local filesystem paths.

## Risks
Returning a mutable reference exposes internal state, so callers can bypass value-set tracking or callbacks. Notification policy must be chosen correctly for global versus local settings to avoid stale source caches.

## Test/Build Signals
Build coverage comes from LLDB command and settings compilation: virtual overrides must match `OptionValue` or `OptionGroup`, type tags must stay in sync with `OptionValue::Type`, and parser errors surface through `Status`/`llvm::Error`. Runtime signals are command option parsing, tab completion, settings dump/JSON output, and reset-to-default behavior.
