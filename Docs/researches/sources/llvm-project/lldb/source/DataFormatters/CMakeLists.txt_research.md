# Research: sources/llvm-project/lldb/source/DataFormatters/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `lldbDataFormatters` library target and its source, header, LLVM component, and LLDB library dependencies. It is the build manifest for LLDB's data-formatting subsystem.

## Important APIs and Data Structures

- `add_lldb_library(lldbDataFormatters NO_PLUGIN_DEPENDENCIES ...)` creates the library.
- Source entries include formatter manager/cache/classes, bytecode and section loading, helpers, string printing, type category/map/format/summary/synthetic, value-object printing, vector support, and C++ function pointer summaries.
- `ADDITIONAL_HEADER_DIRS` points to `${LLDB_INCLUDE_DIR}/lldb/DataFormatters`.
- `LINK_COMPONENTS` includes LLVM `Support`.
- `LINK_LIBS` includes `lldbCore`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbValueObject`.

## Control Flow

CMake consumes this file during LLDB configuration, collects listed sources into the `lldbDataFormatters` target, wires include metadata, links LLVM support, and links the LLDB libraries needed by data formatter implementation files.

## Dependencies

The manifest depends on LLDB's CMake helper macros and the existence of the listed `.cpp` files and linked library targets.

## Integration Points

The resulting library is linked by LLDB components that need data visualization, summaries, synthetics, and value-object printing. It is also the build boundary that prevents formatter code from directly depending on plugin loading through `NO_PLUGIN_DEPENDENCIES`.

## Risks

Missing a source file here causes unresolved symbols or omitted functionality. Adding an implementation that requires a new LLDB library without updating `LINK_LIBS` can break static or shared builds. Source order is usually not semantically important, but generated build files must stay in sync with target dependencies.

## Test/Build Signals

Build signals include successful CMake configuration and compilation of `lldbDataFormatters` in static and shared LLDB builds. Link signals include no unresolved formatter, value-object, interpreter, or target symbols. Runtime signals come indirectly from data formatter tests using summaries, synthetics, bytecode, and string printers.
