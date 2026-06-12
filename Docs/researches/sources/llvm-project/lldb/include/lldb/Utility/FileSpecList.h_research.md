# Research: sources/llvm-project/lldb/include/lldb/Utility/FileSpecList.h

## Purpose
`FileSpecList.h` provides list containers for path-like LLDB objects: plain `FileSpec` lists and `SupportFile` lists. They centralize append, uniqueness, lookup, mutation, and dumping behavior.

## Important APIs/Data Structures
`SupportFileList` stores `std::shared_ptr<SupportFile>` objects and exposes iterators, `Append`, `AppendIfUnique`, `GetSize`, `GetFileSpecAtIndex`, `FindFileIndex`, and variadic `EmplaceBack`. `FileSpecList` stores a `std::vector<FileSpec>` and exposes constructors, assignment, `Append`, `AppendIfUnique`, `Clear`, `Dump`, `FindFileIndex`, `GetFileSpecAtIndex`, `MemorySize`, `IsEmpty`, `GetSize`, `Insert`, `Replace`, `Remove`, iterators, and `files()`.

## Control Flow
Clients build ordered lists by appending or inserting entries. Lookup starts at a caller-provided index and compares either full paths or partial specs. Uniqueness helpers avoid duplicates according to the same file comparison semantics. Dumps iterate in list order and write through `Stream`.

## Dependencies
This header depends on `FileSpec`, `SupportFile`, LLDB forward declarations, standard vector, cstddef, and a forward declaration for `Stream`.

## Integration Points
The lists are used by compile units, symbol contexts, module support-file metadata, and any LLDB code that needs ordered path collections. `SupportFileList` carries richer source/support-file objects while `FileSpecList` remains a lightweight path collection.

## Risks
Index-return APIs must clearly distinguish not-found values from valid indices. Full versus partial path matching can change lookup results. Shared support-file ownership should avoid dangling objects, but callers need to handle null or out-of-range requests defensively.

## Test/Build Signals
Useful tests cover append order, duplicate detection, find-from-index behavior, full/partial matching, insert/replace/remove bounds, memory sizing, and dump formatting. Build failures affect source and module metadata users.
