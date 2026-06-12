# Research: sources/llvm-project/lldb/unittests/Process/minidump/CMakeLists.txt

## Purpose
This CMake file defines the `LLDBMinidumpTests` unit test target and registers minidump fixture inputs.

## Important APIs/Data Structures
It uses `add_lldb_unittest` with `MinidumpParserTest.cpp` and `RegisterContextMinidumpTest.cpp`, links LLVM `ObjectYAML` and `Support`, and links LLDB libraries including `lldbCore`, `lldbHost`, `lldbTarget`, `lldbPluginProcessUtility`, `lldbPluginProcessMinidump`, `lldbUtilityHelpers`, and `LLVMTestingSupport`. `test_inputs` lists four `.dmp` files passed to `add_unittest_inputs`.

## Control Flow
CMake creates the test executable, attaches required link dependencies, then arranges for fixture minidumps to be available at test runtime.

## Dependencies
Dependencies are the minidump process plugin, utility process register code, LLDB testing helpers, and the listed binary input dumps.

## Integration Points
The target integrates minidump parser and register-context tests into LLDB's unittest build and ensures `GetInputFilePath` can locate dump fixtures.

## Risks
Missing or stale `.dmp` inputs will break runtime tests even if compilation succeeds. Link library ordering or optional plugin availability can also affect the target.

## Test/Build Signals
Successful configuration/build signals that minidump test sources and inputs are registered; passing `LLDBMinidumpTests` validates the linked minidump plugin behavior.
