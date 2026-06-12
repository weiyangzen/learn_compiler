# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_arm64.cpp

## Purpose
Implements the shared POSIX AArch64 register metadata layer, including helpers for optional architectural register groups.

## Important APIs/data structures
Important APIs include GPR/FPR classification plus `IsSVE`, `IsSME`, `IsPAuth`, `IsTLS`, `IsMTE`, `IsFPMR`, `IsGCS`, and `IsPOE`, along with standard register metadata queries.

## Control flow
Construction stores a `RegisterInfoPOSIX_arm64` owner. Metadata queries and register-set lookup delegate to that object. Classification helpers ask the metadata object whether a register belongs to base or optional AArch64 feature sets. Invalidation is a no-op.

## Dependencies
Depends on the paired header, `RegisterInfoPOSIX_arm64`, and LLDB utility headers for register contexts.

## Integration points
Used by concrete POSIX AArch64 process plugins that implement actual GPR/FPR and optional feature register transfer while sharing enumeration logic.

## Risks
Feature-register availability and numbering are delegated; if metadata and process I/O support disagree, LLDB may expose registers that cannot be read or hide supported registers. Size/offset helpers assume valid register indices.

## Test/build signals
Build signals include successful AArch64 metadata API calls. Runtime signals include correct SVE/SME/PAuth/TLS/MTE/FPMR/GCS/POE register set visibility and base GPR/FPR classification.
