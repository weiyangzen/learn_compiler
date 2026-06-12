# Research: sources/llvm-project/lldb/tools/CMakeLists.txt

## Purpose

This CMake file selects and orders LLDB tool subdirectories. It builds always-on tools, excludes test-only or fuzzer tools from the default build, and gates platform-specific tools such as `debugserver`, `darwin-debug`, `darwin-mte-launcher`, and `lldb-server`.

## Important APIs and Data Structures

- `add_subdirectory(...)` adds standard CMake subdirectories.
- `add_lldb_tool_subdirectory(...)` adds LLDB tool subdirectories through LLDB's helper macro.
- `LLDB_BUILD_LLDBRPC`, `LLDB_CAN_USE_LLDB_RPC_SERVER`, `LLDB_ENABLE_MTE`, `LLDB_USE_SYSTEM_DEBUGSERVER`, and `LLDB_CAN_USE_LLDB_SERVER` gate optional tools.
- `EXCLUDE_FROM_ALL` keeps `lldb-test` and `lldb-fuzzer` out of the default build.

## Control Flow

CMake first adds common tools such as `argdumper`, `driver`, and `intel-features`. It adds `lldb-test` and `lldb-fuzzer` as excluded subdirectories so they build only when depended on. It then adds primary tools including `lldb-instr`, `lldb-dap`, and `lldb-mcp`, conditionally adds LLDB RPC tools, adds Darwin-only helpers and `debugserver`, conditionally adds `lldb-server`, and finally adds `yaml2macho-core`.

## Dependencies

The file depends on LLDB CMake helper macros and platform/configuration variables established by the parent LLDB build. Tool subdirectories supply their own sources and link dependencies.

## Integration Points

This is the top-level switchboard for LLDB tools. It affects which tool binaries exist for lit substitutions, packaging, framework inclusion, and downstream test dependencies such as `have_lldb_server` and `lldb_system_debugserver`.

## Risks

Incorrect gating can build Darwin-only code on unsupported hosts or omit required tools from test configurations. The distinction between `add_subdirectory` and `add_lldb_tool_subdirectory` matters for LLDB-specific target properties. Excluding `lldb-test` from all is intentional but requires dependency targets to request it explicitly.

## Test and Build Signals

Build signals include presence of expected tool targets for the host platform, absence of Darwin-only targets on non-Darwin systems, and `lldb-test` building when required by check targets. Test signals include lit substitutions resolving to built tools and `lldb-server` tests being enabled only when the target exists.
