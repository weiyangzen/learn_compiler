# Research: sources/llvm-project/lldb/utils/TableGen/CMakeLists.txt

## Purpose
Defines the lldb-tblgen utility target when it is not already available from LLVM exports.

## Important APIs/Data Structures
add_tablegen, LLDB_TABLEGEN_TARGETS, set(LLVM_TARGET_DEFINITIONS), tablegen, add_public_tablegen_target.

## Control Flow
The file avoids duplicate standalone builds by conditionally creating lldb-tblgen from LLDBTableGen.cpp and backend sources, records the target, and adds a public tablegen target.

## Dependencies
Depends on LLVM TableGen CMake helpers, LLDBTableGen sources, and LLVM support libraries.

## Integration Points
Makes LLDB-specific TableGen backends available to generate option and property definitions during the build.

## Risks
Standalone LLDB builds may import lldb-tblgen from LLVMConfig; duplicate target handling is why the guard exists.

## Test/Build Signals
Build signal is successful creation or reuse of the lldb-tblgen target and LLDB tablegen public target.
