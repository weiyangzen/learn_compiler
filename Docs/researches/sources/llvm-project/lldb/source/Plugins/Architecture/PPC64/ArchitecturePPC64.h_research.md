# Research: sources/llvm-project/lldb/source/Plugins/Architecture/PPC64/ArchitecturePPC64.h

## Purpose
Declares the PPC64 architecture plugin interface for LLDB.

## Important APIs and Data Structures
`ArchitecturePPC64` derives from `Architecture`. It declares plugin registration/naming, no-op `OverrideStopInfo`, `GetBytesToSkip`, and `AdjustBreakpointAddress`. The factory and constructor are private.

## Control flow
The implementation's factory selects this plugin for PPC64 ELF targets. LLDB calls `GetBytesToSkip` during stepping/prologue handling and `AdjustBreakpointAddress` during breakpoint placement.

## Dependencies
Includes `lldb/Core/Architecture.h`. Method signatures depend on `Symbol`, `Address`, `Thread`, and LLVM string refs through inherited plugin APIs.

## Integration points
The class connects PPC64 ELF local-entry semantics with LLDB's generic architecture hooks for stepping and breakpoint adjustment.

## Risks
The class is small but behavior is symbol-metadata-sensitive. If callers provide symbols without valid local-entry flags, address adjustment may be skipped.

## Test/Build Signals
Compilation verifies the architecture override signatures. Functional signals include plugin selection for PPC64 ELF and correct breakpoint/prologue behavior around local entry points.
