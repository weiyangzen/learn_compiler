# Research: sources/llvm-project/compiler-rt/lib/orc/elfnix_platform.cpp

## Purpose

`elfnix_platform.cpp` implements ORC runtime platform support for ELF-on-Unix-like targets. It manages JITDylib load state, ELF init/fini sections, EH frame registration, thread-local storage blocks, atexit/finalize callbacks, dlfcn-style APIs, TLS access helpers, and JIT dispatch wrapper entry points.

## Important APIs and Data Structures

The central type is `ELFNixPlatformRuntimeState`, with `PerJITDylibState`, `AtExitEntry`, `TLSInfoEntry`, and `TLSDescriptor`. Exported wrapper APIs include platform bootstrap/shutdown, JITDylib registration, init/fini section registration, object-section registration, and pthread-key creation. Runtime APIs include `__orc_rt_elfnix_tls_get_addr_impl`, `___orc_rt_elfnix_tlsdesc_resolver_impl`, `__orc_rt_elfnix_cxa_atexit`, `__orc_rt_elfnix_atexit`, `__orc_rt_elfnix_cxa_finalize`, `__orc_rt_elfnix_jit_dl*`, and `__orc_rt_elfnix_run_program`.

## Control Flow

Bootstrap records the platform JITDylib handle and resolves frame-registration functions. Object registration adds EH frame and thread-data ranges. Init and fini sections are tracked per JITDylib using `RecordSectionsTracker`; `dlopen` requests dependency information from the JIT, opens dependencies, increments reference counts, and runs new initializers. `dlupdate` processes newly registered sections for an already open JITDylib. `dlclose` runs fini sections and atexit callbacks when references drop. TLS helper thunks map template thread-data ranges to per-thread copies using pthread-specific TLV managers.

## Dependencies

The file depends on `elfnix_platform.h`, `error.h`, `jit_dispatch.h`, `record_section_tracker.h`, `wrapper_function_utils.h`, pthread APIs, EH frame registration hooks, STL maps/vectors/unordered maps, mutexes, and SPS serialization tags defined in the header.

## Integration Points

It is the ELF platform endpoint for ORC JITLink runtime support. JITLink registers object metadata through wrappers, generated TLS access sequences call the assembly stubs that reach these helpers, JITed code calls the exported atexit and dlfcn replacements, and controller callbacks provide dependency and symbol lookup data.

## Risks

State is singleton-based and must be initialized before use. Init/fini and reference counts must remain balanced across registration, update, and close. TLS data lookup depends on registered thread-data section ranges and pthread key creation. EH frame registration uses weak or resolved runtime functions that may differ by platform. `DLFcnError` is shared rather than thread-local.

## Test and Build Signals

Build signals include successful Unix compilation with pthread and unwinder/frame dependencies. Runtime signals include constructors and destructors running once per load/update cycle, EH frames being registered/deregistered, TLS variables receiving per-thread storage, correct dependency traversal, successful `dlsym` lookups via JIT dispatch, and `__orc_rt_elfnix_run_program` returning the JITed entry result.
