# Research: sources/linux/lib/Kconfig.debug

## Purpose
This file defines the top-level "Kernel hacking" configuration tree. It gathers printk diagnostics, compiler/debug-info options, generic debugging instruments, memory debugging, lock debugging, fault injection, coverage, runtime tests, architecture debug menus, and Rust debug options.

## Important APIs and data structures
The file is a Kconfig menu hierarchy. Major menu or symbol groups include `PRINTK_TIME`, `DYNAMIC_DEBUG`, `DEBUG_INFO`, `DEBUG_INFO_BTF`, `FRAME_POINTER`, `OBJTOOL`, `DEBUG_FS`, `DEBUG_KERNEL`, `DEBUG_OBJECTS`, `DEBUG_VM`, `CODE_TAGGING`, `MEM_ALLOC_PROFILING`, `LOCKDEP`, `KCOV`, `RUNTIME_TESTING_MENU`, many `TEST_*` symbols, and Rust debug symbols.

It sources specialized debug Kconfig files including `lib/Kconfig.kgdb`, `lib/Kconfig.ubsan`, `lib/Kconfig.kcsan`, `lib/Kconfig.kasan`, `lib/Kconfig.kfence`, and `lib/Kconfig.kmsan`.

## Control flow
Kconfig presents nested menus and evaluates dependency/default/select rules. Enabling broad debug options exposes narrower settings, such as debug-info compression choices under `DEBUG_INFO`, KUnit tests under runtime testing, or sanitizer-specific files under memory/generic debugging sections.

## Dependencies
Dependencies span compiler capability probes, architecture symbols, tracing, KUnit, modules, debugfs, stacktrace support, objtool, RCU, networking, memory-management debug support, and Rust support. Because this file sources several other Kconfig files, its menu placement determines where KGDB, KASAN, KCSAN, KFENCE, KMSAN, and UBSAN appear.

## Integration points
`sources/linux/lib/Makefile` consumes many symbols defined here to build debug/test objects such as `test_ubsan.o`, `alloc_tag.o`, `fault-inject.o`, `dynamic_debug.o`, `ubsan.o`, and numerous KUnit or runtime test objects. `MEM_ALLOC_PROFILING` specifically enables `alloc_tag.o`; `DEBUG_FS` is relevant to 842 debugfs counters; sanitizer symbols influence both compiler instrumentation and Makefile sanitizer exclusions.

## Risks
Debug symbols can substantially change compiler flags, generated metadata, runtime behavior, boot-time tests, and module availability. Since many options are hidden behind capability symbols, an apparently valid config may differ by architecture or compiler. Test options can intentionally trigger faults or long-running workloads and should not be treated as harmless build-only toggles.

## Test/build signals
The main signal is configuration and allmodconfig/allyesconfig coverage across architectures. Specific checks include successful menu resolution for sourced sanitizer/debug files, compilation of selected test modules, generated BTF/debug-info outputs when requested, and runtime availability of debugfs, KCOV, lockdep, or KUnit tests matching the selected symbols.
