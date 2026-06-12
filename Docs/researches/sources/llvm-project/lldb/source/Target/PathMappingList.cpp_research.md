# Research: sources/llvm-project/lldb/source/Target/PathMappingList.cpp

## Purpose
Maintains source-path remapping pairs for target/source maps, including normalization, mutation notifications, JSON dumping, forward remapping, reverse remapping, and file existence lookup.

## Important APIs/data structures
`PathMappingList` stores vector pairs of normalized `ConstString` paths, a modification ID, pair and callback mutexes, and optional changed callback/baton. `NormalizePath` uses `FileSpec` normalization.

## Control flow
Append/insert/replace/remove operations lock the pair list, update `m_mod_id`, normalize inputs, then call `Notify` outside the pair lock. `RemapPath` scans pairs in order, handles the special `.` prefix for relative paths, appends remaining components using the original path style, and optionally requires existence. `ReverseRemapPath` maps a local replacement prefix back to the original prefix. `FindFile` normalizes the original path using host style before remapping with existence checking.

## Dependencies
Uses `FileSpec`, `FileSystem`, LLVM path style helpers, `ConstString`, `Status`, `Stream`, and JSON support.

## Integration points
Used by target source-map settings, debug-info source lookup, breakpoint/source display, and remote-to-local path translation.

## Risks
Pair order determines the first remap result. Locking must avoid callback deadlocks, hence notification happens after mutation. Path-style guessing and relative `.` handling are subtle and platform-sensitive.

## Test/build signals
Signals include source-map setting tests, breakpoint source lookup with remapped paths, reverse-remap tests, JSON serialization tests, and cross-platform path-style tests.
