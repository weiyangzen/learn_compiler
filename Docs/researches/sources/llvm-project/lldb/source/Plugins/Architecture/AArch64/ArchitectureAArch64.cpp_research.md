# Research: sources/llvm-project/lldb/source/Plugins/Architecture/AArch64/ArchitectureAArch64.cpp

## Purpose
Implements AArch64-specific LLDB architecture behavior, primarily plugin selection, dynamic SVE/SME register resizing, memory-tag manager exposure via the header, and trap-instruction validation.

## Important APIs and Data Structures
Important functions are `Initialize`, `Terminate`, `Create`, `ReconfigureRegisterInfo`, and `IsValidTrapInstruction`. Helpers `UpdateARM64SVERegistersInfos` and `UpdateARM64SMERegistersInfos` resize Z/P/FFR and ZA registers based on `vg`, `svg`, or Darwin `svl`. The implementation manipulates `DynamicRegisterInfo`, `DataExtractor`, `DataBufferHeap`, `RegisterContext`, and LLDB register metadata.

## Control flow
The plugin factory accepts `aarch64`, `aarch64_be`, and `aarch64_32` machines. Register reconfiguration reads `vg` and `svg` before invalidating offsets, falls back to Darwin `svl` when `svg` is absent, updates SVE and SME register byte sizes, recomputes register offsets, and replaces the register-data buffer with a heap buffer sized to the new layout. Trap validation reads 32-bit little-endian instructions and accepts AArch64 breakpoint encodings that match the reference opcode mask and the default debugtrap immediate.

## Dependencies
Includes LLDB plugin, architecture, register context, arch spec, data buffer, and data extractor headers plus LLVM endian helpers. The CMake file links this implementation with `lldbPluginProcessUtility`, `lldbCore`, `lldbTarget`, `lldbUtility`, and LLVM `Support`.

## Integration points
The architecture plugin is selected by `PluginManager` for AArch64 targets. Register reconfiguration is triggered when writable register `vg` changes or when LLDB needs to adapt to target-reported vector lengths. Trap validation supports breakpoint and debugtrap handling.

## Risks
Register resizing assumes valid vector granules no larger than 32, or Darwin `svl` no larger than 256 bytes. Incorrect `vg`/`svg` values can produce wrong register sizes or data-buffer layout. The trap validator reads little-endian encodings even though the factory accepts big-endian AArch64, so endian assumptions deserve attention.

## Test/Build Signals
Build success for `lldbPluginArchitectureAArch64` is the compile signal. Runtime signals include correct SVE/SME register sizes after `vg`/`svg` changes, stable register reads after reconfiguration, memory tagging availability through the architecture object, and breakpoint validation for AArch64 traps.
