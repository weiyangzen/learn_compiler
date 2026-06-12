# Research: sources/llvm-project/compiler-rt/lib/asan/scripts/asan_symbolize.py

## Purpose
This Python script post-processes ASan logs by translating raw program counters, module names, and offsets into function/file/line frames. It supports LLVM symbolizer, platform symbolizers, Breakpad files, Darwin dSYM hints, module maps, sysroot rewriting, and externally loaded plugins.

## Important APIs/Data Structures
Core symbolizer types are `Symbolizer`, `LLVMSymbolizer`, `Addr2LineSymbolizer`, `DarwinSymbolizer`, `BreakpadSymbolizer`, and `ChainSymbolizer`. `SymbolizationLoop` owns log parsing and dispatch. `AsanSymbolizerPlugInProxy` manages plugin lifetime and filtering hooks. `ModuleDesc` and `ModuleMap` model Darwin module-map records with architecture, load range, path, and UUID. Global options include `demangle`, `binutils_prefix`, `fix_filename_patterns`, and `force_system_symbolizer`.

## Control Flow
Startup configures logging, loads plugin files, installs built-in `ModuleMapPlugIn` and `SysRootFilterPlugIn`, parses command-line flags, and runs `SymbolizationLoop.process_logfile()`. Each parseable frame is normalized, passed through plugin path filters, then symbolized through Breakpad, LLVM symbolizer, and finally `addr2line` or `atos`. Darwin dSYM hints can cause per-binary LLVM symbolizer reuse or recreation.

## Dependencies
The script depends on Python standard modules, `llvm-symbolizer`, `addr2line`, Darwin `atos` and `otool`, and optional Breakpad sidecar files. It assumes ASan log formats and platform module naming conventions.

## Integration Points
It is a developer/test utility for ASan reports and can be invoked directly with logs on stdin or `--logfile`. Plugins can register arguments and rewrite binary/module descriptions without patching this file.

## Risks
Several paths depend on external tool behavior and can fail silently into fallback symbolizers. Module-map UUID validation is Darwin-specific. Plugin execution uses `exec`, so plugin input must be trusted. The code contains legacy compatibility assumptions and duplicated lines, so behavior should be regression-tested before cleanup.

## Test/Build Signals
Useful checks are symbolizing a small ASan crash log with `llvm-symbolizer`, forcing `--force-system-symbolizer`, testing `-s` sysroot rewriting, and exercising `--module-map` with and without UUID validation.
