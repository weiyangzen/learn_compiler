# Research: sources/llvm-project/lldb/tools/driver/CMakeLists.txt

## Purpose

`CMakeLists.txt` builds the `lldb` command-line driver, generates its option parser from TableGen, applies Apple-specific plist/codesign settings, and wires required LLDB/LLVM libraries.

## Important APIs and Data Structures

- `tablegen(LLVM Options.inc -gen-opt-parser-defs)` and `LLDBOptionsTableGen` generate option definitions from `Options.td`.
- `LLDB_DRIVER_LINK_LIBS` includes `liblldb`, `lldbHost`, `lldbUtility`, plus Windows Python path setup when needed.
- `add_lldb_tool(lldb Driver.cpp Platform.cpp ...)` declares the executable.

## Control Flow

CMake first configures option generation, applies Apple info-plist and codesigning/entitlement choices, adjusts AIX source definitions, constructs link libraries, declares the driver target, adds dependencies on generated option tables, and optionally sets framework rpaths.

## Dependencies

Depends on LLVM/LLDB CMake macros, TableGen, Apple linker/plist behavior, platform conditionals, and LLDB framework build variables.

## Integration Points

Integrates `Driver.cpp`, `Platform.cpp`, and `Options.td` into the main `lldb` executable. Generated `Options.inc` is included by `Driver.cpp`, so target dependencies are required for correct build ordering.

## Risks

Global mutation of `CMAKE_EXE_LINKER_FLAGS` for Apple plist embedding can affect scope more broadly than target-local properties. Incorrect rpath settings break framework builds. Missing `LLDBOptionsTableGen` dependency would cause generated-header races.

## Test and Build Signals

Build signals include generated `Options.inc`, successful `lldb` target link, correct Apple plist embedding/codesign behavior, Windows Python path setup linkage, and framework rpath validation.
