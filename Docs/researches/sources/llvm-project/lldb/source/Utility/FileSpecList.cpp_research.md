# Research: sources/llvm-project/lldb/source/Utility/FileSpecList.cpp

## Purpose
`FileSpecList.cpp` implements ordered collections of `FileSpec` values and support-file variants. It provides append, uniqueness, search, compatibility matching, dumping, indexing, and memory-size helpers.

## Important APIs/data structures
The key types are `FileSpecList` and `SupportFileList`. `FileSpecList` stores `m_files`; `SupportFileList` stores support-file entries that include a `FileSpec` plus source-remapping metadata. Important APIs include `Append`, `AppendIfUnique`, `Clear`, `Dump`, `FindFileIndex`, `FindCompatibleIndex`, `GetFileSpecAtIndex`, `GetSupportFileAtIndex`, `MemorySize`, and `GetSize`.

## Control flow
Appending pushes entries or skips duplicates for uniqueness APIs. `FindFileIndex` scans from a start index and compares either full paths or filenames based on the `full` flag. `SupportFileList::FindCompatibleIndex` evaluates source-map compatibility, including exact paths, remapped paths, and ambiguous/no-match states.

## Dependencies
The file depends on `FileSpecList.h`, `ConstString.h`, `LLDBLog.h`, `Log.h`, `RealpathPrefixes.h`, and `Stream.h`.

## Integration points
Modules, compile units, source lookup, debug map handling, and source-remapping workflows use these lists to resolve user/file references to indexed support files.

## Risks
Linear scans can be costly for large support-file lists. Compatibility matching can be ambiguous if multiple files share basenames or remapped paths. Source-map behavior depends on `RealpathPrefixes` and must stay consistent with broader source lookup policy.

## Test/build signals
`FileSpecList.cpp` is part of `lldbUtility`. Tests should cover duplicate suppression, filename-only searches, full-path searches, source remapping compatibility, ambiguous matches, invalid indexes, and dump formatting.
