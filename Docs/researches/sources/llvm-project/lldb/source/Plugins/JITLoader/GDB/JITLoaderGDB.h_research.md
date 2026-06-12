# Research: sources/llvm-project/lldb/source/Plugins/JITLoader/GDB/JITLoaderGDB.h

## Purpose
This header declares the LLDB JITLoader implementation for the GDB JIT debugging interface. It defines the plugin lifecycle, process event hooks, descriptor-reading helpers, and state needed to track JIT-loaded modules.

## Important APIs and Data Structures
`JITLoaderGDB` derives from `lldb_private::JITLoader`. Public APIs include the constructor, destructor, `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, `CreateInstance`, `DebuggerInitialize`, `GetPluginName`, `DidAttach`, `DidLaunch`, and `ModulesDidLoad`. Private APIs include `GetSymbolAddress`, `SetJITBreakpoint`, `DidSetJITBreakpoint`, `ReadJITDescriptor`, templated `ReadJITDescriptorImpl`, `JITDebugBreakpointHit`, and the declared `ProcessStateChangedCallback`.

The core state is `JITObjectMap`, a `std::map<lldb::addr_t, const lldb::ModuleSP>` from target in-memory object addresses to LLDB modules, plus `m_jit_break_id` and `m_jit_descriptor_addr`.

## Control flow
The JIT loader is instantiated per process through `CreateInstance`. Attach, launch, and module-load notifications attempt to set the JIT breakpoint. Breakpoint hits dispatch through the static callback into the instance's descriptor reader.

## Dependencies
The header includes `<map>`, `lldb/Target/JITLoader.h`, and `lldb/Target/Process.h`. It depends on LLDB module lists, symbols, breakpoints, process callbacks, and smart pointer aliases.

## Integration points
This class plugs into the `JITLoader` base interface and LLDB's plugin manager. It receives process lifecycle callbacks from LLDB and uses target module lists to discover GDB JIT interface symbols.

## Risks
The map stores `const ModuleSP` values, which prevents replacing stored shared pointers directly and reflects append/remove semantics. `ProcessStateChangedCallback` is declared but not implemented in the visible source, so future references would fail to link unless added elsewhere. The templated descriptor reader is private and must remain defined in the `.cpp` file for the pointer widths used there.

## Test/Build Signals
Build validation comes from compiling the `.cpp` implementation against this interface. Runtime tests should verify process lifecycle callbacks, breakpoint ID cleanup in the destructor, module map updates, and descriptor parsing for both 32-bit and 64-bit targets.
