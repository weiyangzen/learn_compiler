# Research: sources/llvm-project/lldb/tools/lldb-dap/tool/CMakeLists.txt

## Purpose
Builds the native `lldb-dap` executable and its TableGen-generated option parser definitions.

## Important APIs/Data Structures
Key CMake structures are `LLVM_TARGET_DEFINITIONS Options.td`, `tablegen(LLVM Options.inc -gen-opt-parser-defs)`, `add_public_tablegen_target(LLDBDAPOptionsTableGen)`, `LLDB_DAP_LINK_LIBS`, and `add_lldb_tool(lldb-dap ...)`. Apple builds embed an Info.plist section, and framework builds add RPATHs.

## Control Flow
CMake first generates `Options.inc`, then compiles `lldb-dap.cpp` into the `lldb-dap` tool linked against `lldbDAP`, `liblldb`, `lldbHost`, and Windows Python path setup when needed. Dependencies ensure option TableGen runs before compilation.

## Dependencies
Depends on LLVM Option/Support components, LLDB DAP library code, liblldb, host support, TableGen, and platform-specific Apple/framework support.

## Integration Points
Integrates native CLI option definitions with `lldb-dap.cpp` through the generated `Options.inc`. It also connects the tool to installation/framework layout and to the VS Code extension's configured executable path.

## Risks
If link libraries or TableGen dependencies fall out of sync with `lldb-dap.cpp`, builds fail late. Framework RPATH and Apple plist handling are platform-sensitive and can affect packaged/debuggable tool behavior.

## Test/Build Signals
Build signal is the `lldb-dap` CMake target. Option parser changes require `LLDBDAPOptionsTableGen`; platform packaging is exercised by Apple/framework build configurations.
