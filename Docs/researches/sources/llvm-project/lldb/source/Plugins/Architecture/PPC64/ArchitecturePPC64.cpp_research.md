# Research: sources/llvm-project/lldb/source/Plugins/Architecture/PPC64/ArchitecturePPC64.cpp

## Purpose
Implements PPC64 ELF-specific LLDB architecture behavior for local-entry-point handling.

## Important APIs and Data Structures
Core methods are `Initialize`, `Terminate`, `Create`, `GetBytesToSkip`, and `AdjustBreakpointAddress`. Helper `GetLocalEntryOffset` decodes the PPC64 ELF local entry offset from a symbol's flags using `llvm::ELF::decodePPC64LocalEntryOffset`.

## Control flow
The factory accepts PPC64 triples only when the object format is ELF. `GetBytesToSkip` checks whether the current address is the symbol file address plus the local entry offset; if so, it returns the symbol's prologue byte size. `AdjustBreakpointAddress` slides a breakpoint address by the local entry offset when present.

## Dependencies
Uses LLDB plugin, symbol/function, register, target, thread, and arch-spec headers plus LLVM ELF binary-format helpers. The CMake target links process utility, core, target, utility, and LLVM `Support`.

## Integration points
The plugin integrates with symbol stepping and breakpoint placement. It ensures PPC64 ELF local entry points are handled correctly when a function has both global and local entry semantics.

## Risks
The implementation relies on symbol flags containing valid PPC64 ELF `st_other` local-entry data. It only applies to ELF PPC64, so non-ELF PPC64 targets receive no behavior from this plugin.

## Test/Build Signals
Build success for `lldbPluginArchitecturePPC64` is the compile signal. Runtime signals include breakpoints adjusted to local entry offsets and prologue skipping when the current address matches the local entry point.
