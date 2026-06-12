# Research: sources/llvm-project/compiler-rt/lib/orc/macho_platform.cpp

## Purpose

`macho_platform.cpp` implements the ORC runtime's Darwin/MachO platform layer. It models dyld-like JITDylib loading, object symbol tables, ObjC registration, module initializers, compact/DWARF unwind registration, thread-local variables, atexit/finalize, JIT dlfcn APIs, wrapper-call batching, and run-program support.

## Important APIs and Data Structures

The central type is `MachOPlatformRuntimeState`, with nested `JITDylibState`, `MachOExecutorSymbolFlags`, `UnwindSections`, and symbol-table structures. Other important types are `MachOJITDylibDepInfo`, `UnwindSectionInfo`, `TLVDescriptor`, and `MachOPlatformRuntimeTLVManager`. Exported wrapper APIs include platform bootstrap/shutdown, JITDylib registration, object platform-section registration, object symbol-table registration, wrapper-function-call execution, and pthread-key creation. Runtime APIs include `__orc_rt_macho_tlv_get_addr_impl`, `__orc_rt_macho_cxa_atexit`, `__orc_rt_macho_cxa_finalize`, `__orc_rt_macho_jit_dl*`, and `__orc_rt_macho_run_program`.

## Control Flow

Bootstrap creates and initializes singleton state, including unwind callback setup. JITDylibs register by name/header and then receive symbol-table entries and platform sections. Section registration copies MachO metadata, records EH frame/unwind ranges, ObjC data, mod-init sections, and thread-data sections. `dlopen` requests dependency information, opens dependencies, performs lookup/pushes for missing symbols when necessary, registers ObjC objects, and runs module initializers. `dlupdate` initializes newly registered sections, while `dlclose` runs atexit callbacks and deinitializes when references drop. TLV access uses pthread-specific managers to instantiate thread-local copies.

## Dependencies

The file depends on `macho_platform.h`, `bitmask_enum.h`, `error.h`, `interval_map.h`, `jit_dispatch.h`, `record_section_tracker.h`, `wrapper_function_utils.h`, pthread APIs, libunwind dynamic unwind hooks, ObjC runtime hooks, STL containers, and SPS serialization.

## Integration Points

This is the Darwin endpoint for ORC JITLink platform support. JITLink registers MachO-specific metadata through its wrappers, generated TLV stubs call the assembly entry points that reach the C++ TLV helper, JITed code calls the exported dlfcn and cxa functions, and the controller handles dependency/symbol push callbacks.

## Risks

MachO loading semantics are complex: symbol tables must stay valid for `dlsym`, weak/required pushes must be classified correctly, and `Sealed` state affects materialization. ObjC registration, unwind registration, and mod-init execution must occur in the right order. Thread-data ranges and pthread keys must match generated TLV descriptors. Dyld API calls are mutex-guarded, but shared error text remains process state rather than thread-local state.

## Test and Build Signals

Build signals include successful Darwin compilation/linking with ObjC and unwind symbols available or weakly handled. Runtime signals include valid `dlopen`/`dlsym` behavior, module initializers running once per update, ObjC classes/images registering, exceptions unwinding through JITed frames, TLVs resolving per thread, and `__orc_rt_macho_run_program` returning the JITed entry result.
