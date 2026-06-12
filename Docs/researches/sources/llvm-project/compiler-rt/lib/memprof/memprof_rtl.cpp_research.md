# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_rtl.cpp

## Purpose
Implements the main MemProf runtime initialization and instrumentation callbacks. It sets up flags, shadow memory, interceptors, allocator, thread state, signal handling, profile path, and memory access recording entry points.

## Important APIs/Data Structures
Important APIs and globals include `__memprof_shadow_memory_dynamic_address`, `__memprof_profile_filename`, `__memprof_histogram`, `MemprofDie`, `MemprofOnDeadlySignal`, `CheckUnwind`, `memprof_inited`, `memprof_init_is_running`, `memprof_timestamp_inited`, `memprof_init_timestamp_s`, `kHighMemEnd`, `__memprof_load`, `__memprof_store`, histogram variants, `PrintAddressSpaceLayout`, `MemprofInitFromRtl`, and `MemprofInitTime`.

## Control Flow
Initialization caches binary name, initializes flags, sets malloc context size, computes high memory bounds, rejects unsupported static linking, installs die/check callbacks, chooses report path, initializes platform early state, interceptors, ASLR checks, malloc replacement, shadow memory, TSD, deadly signal handlers, allocator, atexit stats, coverage, main thread, and symbolizer. Access callbacks increment normal or histogram shadow counters.

## Dependencies
Depends on allocator, interceptors, internal interface, mapping, stack, stats, thread implementation, sanitizer atomic/flags/interface/libc/symbolizer utilities, and system time.

## Integration Points
Integrates compiler instrumentation callbacks with shadow mapping, allocator profile dumping on deadly signals, shared runtime startup for dynamic builds through `MemprofInitializer`, and external report path customization via weak globals.

## Risks
Risks include recursive initialization, access callbacks before shadow setup, static-linking unsupported cases, signal-time dumping safety, and timestamp initialization before `clock_gettime` is safe. `memprof_init_is_running` gates interceptor behavior.

## Test/Build Signals
Build signals include `MEMPROF_DYNAMIC` constructor behavior and exported interface symbols kept alive by `force_interface_symbols`. Tests should cover early initialization, dynamic preload initialization, scalar load/store counters, histogram callbacks, deadly signal dumping, and report-path selection.

