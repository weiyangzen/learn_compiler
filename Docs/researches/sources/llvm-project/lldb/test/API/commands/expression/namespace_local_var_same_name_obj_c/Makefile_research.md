# Research: sources/llvm-project/lldb/test/API/commands/expression/namespace_local_var_same_name_obj_c/Makefile

## Purpose
Build harness fragment for the `namespace_local_var_same_name_obj_c` LLDB expression API test directory. It declares how the listed test fixture in this directory is compiled before Python API tests drive LLDB against it.

## Important APIs/Data Structures
- `OBJCXX_SOURCES := main.mm util.mm`
- `LD_EXTRAS := -framework Foundation`

## Control Flow
Source variables select the local C, C++, Objective-C, or Objective-C++ fixture inputs that become the test executable. Extra flags or linker settings alter the fixture ABI, debug info, framework linkage, or threading support needed by the test. The final include delegates target construction, default rules, compiler selection, and lldb-test integration to the shared rules file.

## Dependencies
- `Makefile.rules`
- `LD_EXTRAS := -framework Foundation`

## Integration Points
This Makefile integrates with sibling files in the same test directory: `TestNamespaceLocalVarSameNameObjC.py`, `main.mm`, `util.mm`. The Python tests assume this build recipe produces the process image, symbols, and debug information they inspect.

## Risks
- Platform/framework availability can gate the test because Objective-C runtime or Apple frameworks may be required.
- Changing source variable names or omitting `Makefile.rules` would disconnect the fixture from the LLDB test harness.

## Test and Build Signals
Build signal is the presence of `OBJCXX_SOURCES := main.mm util.mm; LD_EXTRAS := -framework Foundation` plus `include Makefile.rules`. Successful LLDB API execution depends on this recipe compiling without changing the expected fixture names.

## Source Notes
- Lines: 6; bytes: 94.
