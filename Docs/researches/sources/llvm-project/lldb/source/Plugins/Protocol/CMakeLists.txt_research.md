# Research: sources/llvm-project/lldb/source/Plugins/Protocol/CMakeLists.txt

## Purpose
Adds protocol plugin subdirectories for LLDB's protocol server layer.

## Important APIs and Data Structures
Contains one build directive, `add_subdirectory(MCP)`, which enables the MCP protocol server plugin subtree.

## Control Flow
CMake descends into `MCP` during plugin configuration. All actual source selection and link choices happen in the nested CMake file.

## Dependencies
Depends on the top-level LLDB plugin CMake layout and the presence of the `MCP` subdirectory.

## Integration Points
Integrates protocol-server plugins into LLDB's global build graph.

## Risks
The file is intentionally narrow; removing or renaming the subdirectory would silently exclude MCP protocol support from the build.

## Test/Build Signals
The build signal is that configuring LLDB visits `Plugins/Protocol/MCP` and creates the MCP plugin target.
