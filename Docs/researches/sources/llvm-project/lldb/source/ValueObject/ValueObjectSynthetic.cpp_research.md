# Research: sources/llvm-project/lldb/source/ValueObject/ValueObjectSynthetic.cpp

## Purpose
Applies data formatter synthetic children to another value object, including formatter front-end lifecycle, child caching, and optional synthetic value replacement.

## Important APIs/Data Structures
- `SyntheticChildren`, `SyntheticChildrenFrontEnd`, `DummySyntheticFrontEnd`, `GetChildAtIndex`, `CalculateNumChildren`, `GetIndexOfChildWithName`, `UpdateValue`, and `CreateSynthFilter`.
- Caches include `m_children_byindex`, `m_name_toindex`, `m_synthetic_children_cache`, `m_synthetic_children_count`, and lazy booleans for child/value capability.

## Control Flow
Construction copies parent data when possible and creates a formatter front-end, optionally on a dereferenced parent. Updates refresh the front-end when parent type changes, clear caches when the front-end asks for refetch, and copy either a synthetic value or parent data. Child lookup uses cached index/name mappings and asks the front-end for missing children.

## Dependencies
- Includes: "lldb/ValueObject/ValueObjectSynthetic.h", "lldb/Core/Value.h", "lldb/DataFormatters/FormattersHelpers.h", "lldb/DataFormatters/TypeSynthetic.h", "lldb/Target/ExecutionContext.h", "lldb/Utility/ConstString.h", "lldb/Utility/LLDBLog.h", "lldb/Utility/Log.h", "lldb/Utility/Status.h", "lldb/ValueObject/ValueObject.h", "llvm/ADT/STLExtras.h", "llvm/Support/Error.h".

## Integration Points
- Part of LLDB value-object/version infrastructure and consumed through normal debugger object inspection or build linkage.
- Output behavior is indirectly covered by LLDB API/unit tests and by successful LLDB library builds.

## Risks
- Synthetic formatter code can return stale, missing, or invalid children, so cache invalidation is central.
- Concurrent child access is guarded by `m_child_mutex`, making lock scope important.
- Formatter dereference and type changes can shift the backend object used by the front-end.

## Test/Build Signals
- Compile `lldb/source/ValueObject` or `lldbVersion` targets and run LLDB API tests that inspect variables, registers, dynamic values, synthetic children, or version output.
- No standalone test is embedded in this file; validation is through integrated LLDB builds and test suites.
