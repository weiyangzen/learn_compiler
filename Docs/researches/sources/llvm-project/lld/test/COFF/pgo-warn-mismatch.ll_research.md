# Research: sources/llvm-project/lld/test/COFF/pgo-warn-mismatch.ll

## Purpose
Tests the `/lto-pgo-warn-mismatch` control for profile-guided ThinLTO control-flow hash mismatch warnings.

## Important APIs/Data Structures
`split-file`, `opt -module-summary`, `llvm-profdata merge`, `lld-link /lto-cs-profile-file`, `/lto-pgo-warn-mismatch`, `/opt:lldlto=2`, and context-sensitive profile text.

## Control Flow
The file contains an IR module and profile text. The first link enables mismatch warnings and must print a function control-flow hash mismatch for `f`; the second disables the warning and must produce no output.

## Dependencies
Uses LLVM profile data, LTO summary loading, LLD's LTO option plumbing, and warning controls.

## Integration Points
Covers the linker-visible LTO diagnostic path between profile ingestion and backend optimization.

## Risks
Users may miss stale profile data if warnings are suppressed accidentally, or get unwanted warnings when explicitly disabled.

## Test/Build Signals
FileCheck expects a mismatch warning in one mode and `count 0` validates silence in the disabled mode.
