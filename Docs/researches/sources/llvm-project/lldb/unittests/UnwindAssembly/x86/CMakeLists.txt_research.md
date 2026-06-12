# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/x86/CMakeLists.txt

## Purpose
This CMake file defines the full x86 unwind assembly inspection unit-test target.

## Important APIs/Data Structures
The target is `UnwindAssemblyx86Tests`, built from `Testx86AssemblyInspectionEngine.cpp`. It links LLVM `Support`, `${LLVM_TARGETS_TO_BUILD}`, `lldbCore`, `lldbSymbol`, and `lldbPluginUnwindAssemblyX86`.

## Control Flow
The file directly registers the unittest target with `add_lldb_unittest`.

## Dependencies
It depends on the parent CMake file only adding this directory when X86 is available in `LLVM_TARGETS_TO_BUILD`.

## Integration Points
This target hosts the broad x86 and i386 unwind-inspection regression suite.

## Risks
The target name capitalization is historically mixed (`UnwindAssemblyx86Tests`). Link dependencies must stay sufficient for the x86 inspection engine.

## Test/Build Signals
Build failures indicate missing X86 backend components or LLDB x86 unwind plugin linkage.
