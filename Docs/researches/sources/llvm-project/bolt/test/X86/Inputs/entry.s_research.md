# Research: sources/llvm-project/bolt/test/X86/Inputs/entry.s

## Purpose
This file is a minimal X86 entry-point and profile-data fixture for BOLT. It defines `_start` with a chain of basic-block labels and embedded `FDATA` comments, giving tests a simple control-flow graph and branch profile annotations without relying on a C runtime.

## Important APIs/Data Structures
The only exported symbol is `_start`. Important labels include `LBB00`, `LFT0`, and `Ltmp0` through `Ltmp11`. The `FDATA` comments encode profile records, including an unknown-source record for `_start` and a branch record from `Ltmp1` back to `LBB00`. The function includes CFI start/end directives but no DWARF debug sections.

## Control Flow
`_start` sets `%eax` to zero, jumps through a linear chain from `Ltmp0` to `Ltmp11`, and returns. `Ltmp1` jumps back to `LBB00`, creating a loop edge represented in the profile data. `LFT0` contains a compare and jump to `Ltmp1`, serving as an additional labeled block for control-flow/profile tests.

## Dependencies
The file depends only on x86-64 assembly syntax and BOLT's profile parser understanding `FDATA` comments. It does not depend on libc, dynamic linker startup code, or external symbols.

## Integration Points
BOLT tests can assemble this as a tiny executable or object and feed the embedded profile information to validate entry-point recognition, CFG construction, branch-count attribution, and handling of unknown profile records.

## Risks
The `FDATA` comments refer to labels by name and offset syntax. Renaming labels, changing label placement, or removing the loop edge can invalidate profile parsing while leaving assembly valid. Because `_start` returns rather than exiting through a syscall, it is primarily a static/rewrite fixture, not a realistic standalone program.

## Test/Build Signals
Expected assembly output defines `_start` and preserves local labels used by BOLT profile references. Useful validation is a BOLT run that accepts the `FDATA` records and reports a CFG containing the back edge from `Ltmp1` to `LBB00`.
