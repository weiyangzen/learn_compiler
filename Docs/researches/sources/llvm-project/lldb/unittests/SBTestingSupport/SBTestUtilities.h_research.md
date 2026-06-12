# Research: sources/llvm-project/lldb/unittests/SBTestingSupport/SBTestUtilities.h

## Purpose
This header declares shared helper APIs for SB API unit tests.

## Important APIs/Data Structures
It declares `DebuggerSupportsLLVMTarget(llvm::StringRef target)` and `LoadCore(lldb::SBDebugger &, llvm::StringRef binary_path, llvm::StringRef core_path)`, returning an `std::pair<lldb::SBTarget, lldb::SBProcess>`.

## Control Flow
The header only declares utility entry points. Callers include it to query build target availability or load a core through a provided debugger.

## Dependencies
Dependencies include `lldb/API/SBDebugger.h`, `llvm/ADT/StringRef.h`, and `<utility>`.

## Integration Points
It is the public surface of the `lldbSBUtilityHelpers` test helper library.

## Risks
The API exposes concrete SB objects and uses paths to YAML fixtures, so callers must coordinate debugger lifetime and fixture validity.

## Test/Build Signals
Successful compilation of users signals that the SB helper declarations match their implementation and linked helper library.
