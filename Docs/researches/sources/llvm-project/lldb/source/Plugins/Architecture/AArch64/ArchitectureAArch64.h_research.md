# Research: sources/llvm-project/lldb/source/Plugins/Architecture/AArch64/ArchitectureAArch64.h

## Purpose
Declares the AArch64 architecture plugin interface for LLDB.

## Important APIs and Data Structures
`ArchitectureAArch64` derives from `Architecture`. It exposes static plugin registration methods, plugin naming, a no-op `OverrideStopInfo`, `GetMemoryTagManager`, `RegisterWriteCausesReconfigure`, `ReconfigureRegisterInfo`, and `IsValidTrapInstruction`. It owns a `MemoryTagManagerAArch64MTE` member.

## Control flow
The static `Create` factory in the implementation constructs this architecture object for supported AArch64 triples. LLDB calls `RegisterWriteCausesReconfigure` to decide whether writing a register should resize register state; only `vg` returns true. `GetMemoryTagManager` returns the embedded MTE manager for memory-tag operations.

## Dependencies
Includes `Plugins/Process/Utility/MemoryTagManagerAArch64MTE.h` and `lldb/Core/Architecture.h`. Method signatures depend on `DynamicRegisterInfo`, `DataExtractor`, `RegisterContext`, and LLVM array/string refs.

## Integration points
The architecture plugin participates in LLDB's architecture plugin registry. It integrates AArch64 MTE support, SVE/SME dynamic register layouts, and target-specific trap validation with generic target, process, and register-context code.

## Risks
The write-trigger policy only names `vg`; systems where `svg` or other registers should force reconfiguration rely on other paths. The embedded memory-tag manager lifetime is tied to the architecture object and returned as a raw pointer.

## Test/Build Signals
Compilation validates the architecture interface. Runtime signals include successful plugin selection for AArch64 triples, MTE memory tag operations resolving a manager, and register reconfiguration after `vg` writes.
