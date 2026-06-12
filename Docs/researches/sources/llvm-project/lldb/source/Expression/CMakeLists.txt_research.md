# Research: sources/llvm-project/lldb/source/Expression/CMakeLists.txt

## Purpose
This CMake file defines the `lldbExpression` library, which collects LLDB expression parsing, DWARF expression evaluation, JIT execution, materialization, REPL, and utility-function support into one build target.

## Important APIs/Data Structures
- `add_lldb_library(lldbExpression NO_PLUGIN_DEPENDENCIES ...)` is the central build declaration.
- Listed sources include `DWARFExpression.cpp`, `ExpressionParser.cpp`, `FunctionCaller.cpp`, `IRExecutionUnit.cpp`, `IRInterpreter.cpp`, `Materializer.cpp`, `LLVMUserExpression.cpp`, `ObjectFileJIT.cpp`, `REPL.cpp`, `UserExpression.cpp`, and related support files.
- `ADDITIONAL_HEADER_DIRS` points at `${LLDB_INCLUDE_DIR}/lldb/Expression`.
- `DEPENDS intrinsics_gen` ensures generated LLVM intrinsic data exists.
- `LINK_COMPONENTS` and `LINK_LIBS` specify LLVM and LLDB dependencies.

## Control Flow
CMake evaluates this file during LLDB configuration, registers all expression source files into the `lldbExpression` target, wires generated dependencies, and attaches required LLVM components and LLDB libraries. There is no runtime control flow in this file; its behavior is build graph construction.

## Dependencies
The target links LLVM `Core`, `DebugInfoDWARF`, `DebugInfoDWARFLowLevel`, `ExecutionEngine`, and `Support`. It links LLDB libraries `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbValueObject`.

## Integration Points
Other LLDB targets consume `lldbExpression` for expression evaluation, function calling, REPL support, JIT object exposure, and DWARF location evaluation. Adding or removing source files here directly changes which expression features are compiled into LLDB.

## Risks
Missing source entries cause unresolved symbols or feature omissions. Missing link libraries may pass partial compilation but fail at link time when expression code touches target, symbol, interpreter, or execution-engine APIs. `NO_PLUGIN_DEPENDENCIES` means plugin coupling should remain explicit elsewhere.

## Test/Build Signals
The primary signal is successful CMake configure and linking of `lldbExpression` and downstream LLDB binaries. Test signals include any expression, DWARF variable-location, utility-function, and REPL tests. Changes should be validated with at least an LLDB build target that links `lldbExpression`.
