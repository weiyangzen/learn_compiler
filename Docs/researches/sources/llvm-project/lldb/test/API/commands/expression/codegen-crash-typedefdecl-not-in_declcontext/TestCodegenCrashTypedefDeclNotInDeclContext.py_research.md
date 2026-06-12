# Research: sources/llvm-project/lldb/test/API/commands/expression/codegen-crash-typedefdecl-not-in_declcontext/TestCodegenCrashTypedefDeclNotInDeclContext.py

## Purpose
LLDB API test module for the `codegen-crash-typedefdecl-not-in_declcontext` expression scenario. It defines module-level inline test registration and exercises inline `%self` commands embedded in companion source or helper methods invoked by the harness.

## Important APIs/Data Structures
- `lldbinline.MakeInlineTest registration`

## Control Flow
The module delegates execution to LLDB inline-test machinery; commands live in source comments.

## Dependencies
- `from lldbsuite.test import lldbinline`
- `from lldbsuite.test import decorators`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- The main risk is false confidence from matching only one compiler/debug-info/runtime shape when expression evaluation behavior varies by target.

## Test and Build Signals
inline-test commands in companion source are the executable test signal.

## Source Notes
- Lines: 5; bytes: 128.
