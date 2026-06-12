# Research: sources/llvm-project/lldb/tools/intel-features/intel-mpx/CMakeLists.txt

## Purpose

`intel-mpx/CMakeLists.txt` builds the MPX-specific command wrapper library used by the aggregate Intel features plugin.

## Important APIs and Data Structures

- Declares `add_lldb_library(lldbIntelMPX cli-wrapper-mpxtable.cpp ...)`.
- Links LLVM `Support` and `TargetParser` components and `liblldb`.

## Control Flow

CMake compiles `cli-wrapper-mpxtable.cpp` into an LLDB library target that the parent `intel-features` build links into `lldbIntelFeatures` when MPX is enabled on Linux.

## Dependencies

Depends on LLDB CMake macros, LLVM Support/TargetParser, and `liblldb`.

## Integration Points

Feeds MPX command implementation into the loadable Intel features plugin.

## Risks

The target is only meaningful when selected by the parent Linux/feature gate. Link component changes in the MPX source require keeping this list aligned.

## Test and Build Signals

Build signal is successful creation of `lldbIntelMPX` and linkage into `lldbIntelFeatures`. Runtime signal is the `mpx-table` command becoming available after plugin load.
