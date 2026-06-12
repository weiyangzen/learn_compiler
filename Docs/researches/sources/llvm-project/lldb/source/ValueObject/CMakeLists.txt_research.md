# Research: sources/llvm-project/lldb/source/ValueObject/CMakeLists.txt

## Purpose
Defines the `lldbValueObject` library target and its source, include, LLVM component, and LLDB library dependencies. It is the build integration point for ValueObject-related implementation files.

## Important APIs/Data Structures
The main build API is `add_lldb_library(lldbValueObject NO_PLUGIN_DEPENDENCIES ...)`. The source list includes `DILAST.cpp`, other DIL parser/evaluator files, and many `ValueObject*` implementations. It declares `${LLDB_INCLUDE_DIR}/lldb/ValueObject` as an additional header directory.

## Control Flow
CMake evaluates the target declaration, compiles listed sources into `lldbValueObject`, links LLVM components `Support`, `Demangle`, and `TargetParser`, then links LLDB libraries including breakpoint, data formatters, expression, host, interpreter, symbol, target, and utility libraries.

## Dependencies
Depends on LLDB's CMake macro layer and the named source files/libraries. Within this work item, it directly includes `DILAST.cpp` in the target.

## Integration Points
This target makes ValueObject code available to the rest of LLDB and connects it to `lldbUtility`, which contains most Utility files researched in this group.

## Risks
Missing a source file here causes link or missing-feature failures. Overdeclared dependencies increase build coupling. The `NO_PLUGIN_DEPENDENCIES` flag controls plugin linkage expectations and should not be changed casually.

## Test/Build Signals
Primary signals are CMake configure success, successful compilation of every listed file, and link success for `lldbValueObject`. Build tests should catch missing source additions and dependency regressions.
