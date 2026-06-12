# Research: sources/llvm-project/lldb/utils/TableGen/LLDBTableGen.cpp

## Purpose
Provides the lldb-tblgen executable entry point and dispatches command-line actions to LLDB TableGen backends.

## Important APIs/Data Structures
ActionType, llvm::cl::opt, LLDBTableGenMain, TableGenMain, EmitJSON, EmitOptionDefs, EmitPropertyDefs, EmitPropertyEnumDefs, llvm_shutdown_obj.

## Control Flow
The program registers actions, parses command-line options, installs stack-trace handling, and calls TableGenMain with LLDBTableGenMain. The callback switches on Action to print records, dump JSON, or emit LLDB option/property outputs.

## Dependencies
Depends on LLDBTableGenBackends.h and LLVM CommandLine, ManagedStatic, PrettyStackTrace, Signals, TableGen Error/Main/Record.

## Integration Points
This binary is invoked by LLDB's build to turn .td records into generated C++ include files.

## Risks
Default action is print-records, so build rules must pass the right generator flag. LeakSanitizer is disabled under ASan because this binary intentionally tolerates TableGen leaks.

## Test/Build Signals
Successful lldb-tblgen invocation produces requested stdout output and returns TableGenMain's status.
