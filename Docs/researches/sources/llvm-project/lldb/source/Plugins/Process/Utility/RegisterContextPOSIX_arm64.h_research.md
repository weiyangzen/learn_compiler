# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_arm64.h

## Purpose
Declares the shared POSIX AArch64 register context base.

## Important APIs/data structures
The class owns `RegisterInfoPOSIX_arm64`, declares standard metadata APIs, GPR/FPR classification, optional feature helpers for SVE, SME, pointer authentication, TLS, MTE, FPMR, GCS, and POE, plus pure virtual GPR/FPR read/write hooks.

## Control flow
The header separates metadata and classification from concrete OS I/O. It also exposes helper accessors for key SVE and FP status register numbers.

## Dependencies
Depends on `RegisterInfoInterface`, `RegisterInfoPOSIX_arm64`, LLDB `RegisterContext`, and logging declarations.

## Integration points
Used by POSIX AArch64 process plugins to share register enumeration and feature-register classification.

## Risks
Subclasses must keep their actual read/write support synchronized with the metadata object's feature model. Missing overrides for optional register sets may surface as read/write failures.

## Test/build signals
Build signals are successful subclassing and use of all metadata helper methods.
