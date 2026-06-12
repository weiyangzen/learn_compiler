# Research: sources/llvm-project/lldb/unittests/Disassembler/CMakeLists.txt

## Purpose
This CMake file conditionally assembles the LLDB Disassembler unit-test target based on LLVM target backends available in the build.

## Important APIs/Data Structures
The main variable is `disas_srcs`, populated only when `LLVM_TARGETS_TO_BUILD` includes supported targets. It appends ARM tests, x86 control-flow tests, and RISC-V disassembler tests. `add_lldb_unittest(DisassemblerTests ...)` creates the test executable.

## Control Flow
CMake starts with an empty source list. ARM, X86, and RISCV blocks append their corresponding source files. If the list remains empty, no `DisassemblerTests` target is created. If non-empty, the target links LLVM `Support` plus all configured target components, and links LLDB core/symbol/target/disassembler/process-utility libraries.

## Dependencies
The target depends on `${LLVM_TARGETS_TO_BUILD}` for backend components and LLDB libraries `lldbCore`, `lldbSymbol`, `lldbTarget`, `lldbPluginDisassemblerLLVMC`, and `lldbPluginProcessUtility`.

## Integration Points
This file maps per-architecture unit tests to build-time target availability. It prevents unsupported architecture tests from compiling when their LLVM MC tables are absent.

## Risks
The ARM append block omits the destination variable in the visible `list(APPEND ...)` call, which would be invalid CMake if unchanged; if this is the actual source, it is a build risk for ARM-enabled configurations. Linking `${LLVM_TARGETS_TO_BUILD}` wholesale can also over-link compared with the selected source set.

## Test/Build Signals
Successful configuration creates `DisassemblerTests` only when at least one supported backend is enabled. Build failure here usually indicates a CMake source-list issue or missing target component linkage.
