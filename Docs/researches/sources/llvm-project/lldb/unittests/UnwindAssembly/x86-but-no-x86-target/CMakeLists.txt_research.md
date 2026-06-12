# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/x86-but-no-x86-target/CMakeLists.txt

## Purpose
This CMake file defines a reduced x86 unwind test target used when LLVM is built without the X86 target backend.

## Important APIs/Data Structures
The target is `UnwindAssemblyX86ButNoX86TargetTests`, built from `Testx86AssemblyInspectionEngine.cpp`. It links LLVM `Support`, `${LLVM_TARGETS_TO_BUILD}`, `lldbCore`, `lldbSymbol`, and `lldbPluginUnwindAssemblyX86`.

## Control Flow
The file directly registers the unittest target with `add_lldb_unittest`.

## Dependencies
It intentionally omits x86 target-backend requirements beyond the LLDB x86 unwind plugin.

## Integration Points
The target verifies graceful failure behavior for x86 unwind inspection when disassembly support is unavailable.

## Risks
If the reduced test starts depending on real X86 disassembly, it will defeat the purpose of this fallback configuration.

## Test/Build Signals
Build or test failures indicate the no-X86-target configuration no longer compiles or no longer fails gracefully.
