# Research: sources/llvm-project/flang/examples/FlangOmpReport/FlangOmpReportVisitor.h

## Purpose
This file declares the OpenMP report data structures and visitor interface used by the plugin action and YAML serializer.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type ClauseInfo`
- `type LogRecord`
- `type OpenMPCounterVisitor`
- `type OmpWrapperType`
- `function ClauseInfo`
- `function normalize_construct_name`
- `function normalize_clause_name`
- `function getLocation`
- `function getName`
- `function Pre`
- `function Post`
- `function PostConstructsCommon`

## Control Flow
Traversal enters OpenMP construct nodes through `Pre`, records nested state, visits clause nodes and clause-detail subnodes, then `PostConstructsCommon` sorts clause data and appends a `LogRecord`.

## Dependencies
Direct source dependencies include:
- `"flang/Parser/parse-tree-visitor.h"`
- `"flang/Parser/parse-tree.h"`
- `"flang/Parser/parsing.h"`
- `"llvm/ADT/DenseMap.h"`
- `"llvm/ADT/SmallVector.h"`
- `"llvm/ADT/StringRef.h"`
- `<string>`

## Integration Points
This file integrates with the example plugin CMake target and Flang frontend plugin registry.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
