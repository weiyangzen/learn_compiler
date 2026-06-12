# Research: sources/llvm-project/compiler-rt/lib/orc/coff_platform.cpp

## Purpose

`coff_platform.cpp` implements the ORC runtime's COFF/Windows platform layer. It provides in-executor dynamic loading semantics for JITDylibs, tracks COFF object sections, runs CRT-style initializer and terminator sections, handles SEH frame registration, implements JIT-side dlfcn entry points, and exposes wrapper functions that the JIT controller can call during materialization and teardown.

## Important APIs and Data Structures

The main internal type is `COFFPlatformRuntimeState`, with nested `JITDylibState`, `XtorSection`, and block-range records. Important exported wrapper APIs include `__orc_rt_coff_platform_bootstrap`, `__orc_rt_coff_platform_shutdown`, `__orc_rt_coff_register_jitdylib`, `__orc_rt_coff_deregister_jitdylib`, `__orc_rt_coff_register_object_sections`, and `__orc_rt_coff_deregister_object_sections`. Runtime-facing APIs include `__orc_rt_coff_jit_dlerror`, `__orc_rt_coff_jit_dlopen`, `__orc_rt_coff_jit_dlupdate`, `__orc_rt_coff_jit_dlclose`, `__orc_rt_coff_jit_dlsym`, `__orc_rt_coff_cxx_throw_exception`, `__orc_rt_coff_onexit`, `__orc_rt_coff_atexit`, and `__orc_rt_coff_run_program`.

## Control Flow

Bootstrap creates the singleton runtime state. The JIT registers a named JITDylib by header address, then registers object sections grouped by section name. CRT initializer sections are inserted by subsection letter and optionally run immediately. `dlopen` resolves a JITDylib by name, asks the JIT for dependency information, opens dependencies first, increments load/reference counts, and runs new initializers. `dlupdate` reruns initialization paths for newly added sections. `dlclose` decrements references, runs pre-terminators/terminators and atexits when a JITDylib becomes unreferenced, and walks dependencies. Deregistration removes object metadata, SEH frames, and block ranges.

## Dependencies

The file depends on Windows APIs and SEH types from `windows.h`, ORC error and wrapper serialization utilities, `JITDispatch` callbacks, executor addresses/ranges, and `debug.h`. It uses STL containers, `std::recursive_mutex`, string views, and maps to hold JITDylib and address-range state.

## Integration Points

This is the COFF endpoint for the ORC platform support protocol. JITLink-side platform plugins call the wrapper functions to register JITDylibs and object sections, JITed code calls the exported dlfcn and atexit replacements, and the run-program wrapper uses `__orc_rt_coff_run_program` to locate and call a JITed `main` equivalent.

## Risks

The singleton and state maps assume platform bootstrap precedes all calls. Reference counts and dependency counts must stay balanced or destructors can run too early or never run. Section-name classification is COFF-specific and sensitive to subsection spelling. SEH lookup uses registered block ranges, so missing ranges break JITed exception handling. `DLFcnError` is a shared string rather than thread-local state.

## Test and Build Signals

Build signals are successful COFF/Windows compilation and linkage against the ORC runtime support objects. Behavioral signals include wrapper calls returning `SPSError` success, correct constructor/destructor ordering, successful `dlsym` lookups through JIT dispatch, working JITed atexit handling, SEH exceptions finding JITDylib bases, and `__orc_rt_coff_run_program` returning the JITed entry point's result.
