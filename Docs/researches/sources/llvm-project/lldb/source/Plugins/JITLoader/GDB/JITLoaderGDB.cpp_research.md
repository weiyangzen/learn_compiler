# Research: sources/llvm-project/lldb/source/Plugins/JITLoader/GDB/JITLoaderGDB.cpp

## Purpose
This file implements LLDB's JIT loader plugin for the GDB JIT debugging interface. It watches for `__jit_debug_register_code`, reads the target's `__jit_debug_descriptor`, imports in-memory object files as LLDB modules, sets section load addresses, and removes modules when the JIT unregisters them.

## Important APIs and Data Structures
The implementation defines local GDB interface structures `jit_code_entry<ptr_t>` and `jit_descriptor<ptr_t>`, plus `jit_actions_t` values `JIT_NOACTION`, `JIT_REGISTER_FN`, and `JIT_UNREGISTER_FN`. `PluginProperties` exposes the generated `enable` setting with default/on/off values. `ReadJITEntry` reads one target entry with architecture-sensitive alignment. `JITLoaderGDB` methods include lifecycle callbacks `DidAttach`, `DidLaunch`, `ModulesDidLoad`, breakpoint setup through `SetJITBreakpoint`, callback `JITDebugBreakpointHit`, descriptor parsing through `ReadJITDescriptor` and `ReadJITDescriptorImpl`, plugin creation, and symbol lookup.

`m_jit_objects` maps target symbol-file addresses to imported `ModuleSP`s. `m_jit_break_id` records the internal breakpoint, and `m_jit_descriptor_addr` records the target address of `__jit_debug_descriptor`.

## Control flow
On attach or launch, and after module loads while no breakpoint has been set, the plugin searches loaded modules for `__jit_debug_register_code` and `__jit_debug_descriptor`. If both are found, it creates an internal breakpoint on the register hook, stores the descriptor address, and immediately reads all existing entries. On breakpoint hit, it reads only the descriptor's relevant entry.

`ReadJITDescriptorImpl` selects the current action and entry list. Register actions read the object from target memory with `ReadModuleFromMemory`, mark its object file as `eTypeJIT`, load symbols, record it in `m_jit_objects`, set load addresses, append the module to the target image list, and emits `ModulesDidLoad`. Unregister actions look up the address in `m_jit_objects`, mark sections unloaded, remove the module from the target image list, and erase the map entry. The callback returns false so execution continues after processing.

## Dependencies
The file depends on LLDB breakpoint, plugin, process, target, module, section, symbol, object file, symbol vendor, data buffer, logging, and properties APIs. It includes `ObjectFileMachO` for Mach-O-specific section address handling and `llvm/Support/MathExtras.h` for alignment.

## Integration points
The plugin registers through `PluginManager::RegisterPlugin` with debugger initialization for settings. It integrates with the GDB JIT debug interface symbols in the inferior, `Process::ReadMemory`, `Process::ReadModuleFromMemory`, `Target::ModulesDidLoad`, the target image module list, and section load/unload lists. The `enable` setting controls whether `CreateInstance` creates the plugin, defaulting to enabled except on Apple vendor triples.

## Risks
The GDB debug structures are read from target memory and must match pointer size, alignment, byte order, and ABI layout. `ReadJITDescriptorImpl` returns false even after successful processing because that value means continue running in breakpoint callback context, which can be easy to misread. Mach-O sections use heuristic load-address adjustment for fake sections. Unregister handling only unloads top-level sections in the module's object file section list. The header declares `ProcessStateChangedCallback`, but this implementation does not define or use it in the visible file.

## Test/Build Signals
Build signals include generated property includes and successful linkage with Mach-O object file support. Runtime tests should cover setting modes, default disabled behavior on Apple triples, breakpoint setup when the GDB symbols appear, reading pre-existing and relevant entries, loading ELF and Mach-O JIT objects from memory, section load addresses, unregister cleanup, and malformed descriptor or entry memory failures.
