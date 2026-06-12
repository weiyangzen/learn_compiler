# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/eh-frame-small-fde.s

## Purpose
Assembly fixture for functions whose FDE starts after the actual function entry, testing offset handling within a small FDE.

## Important APIs/Data Structures
Defines `bar`, `foo`, and `main`; `foo` starts with padding before `.cfi_startproc` and uses `%r13`/`%r14` as synthetic return-address carriers.

## Control Flow
`main` sets a nonstandard return address in `%r13` and jumps to `foo`; the FDE covers only part of `foo`, so parent tests stop inside and verify LLDB computes offsets relative to the FDE correctly.

## Dependencies
Depends on assembler CFI support and LLDB FDE lookup semantics.

## Integration Points
Targets LLDB unwind-plan lookup when code addresses are not at the beginning of an FDE-covered range.

## Risks
Using function-entry-relative offsets instead of FDE-relative offsets yields wrong unwind rules.

## Test/Build Signals
No local RUN lines; parent tests inspect unwinding at the intended stop point.
