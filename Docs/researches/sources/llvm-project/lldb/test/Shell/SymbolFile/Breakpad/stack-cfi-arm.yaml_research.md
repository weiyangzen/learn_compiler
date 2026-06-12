# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/stack-cfi-arm.yaml

## Purpose
This shell YAML test validates parsing of ARM Breakpad stack CFI into an LLDB unwind plan.

## Important APIs/Data Structures
The file combines lit directives with a `--- !minidump` payload. It uses `ThreadList`, `ModuleList`, and `SystemInfo` for an ARM Linux dump. Expected output checks CFA rules using `DW_OP_breg13`, `DW_OP_breg14`, `r7`, and `pc`.

## Control Flow
`yaml2obj` converts the minidump; LLDB loads it as a core, adds `Inputs/stack-cfi-arm.syms`, and runs `image show-unwind -n func0`. FileCheck verifies the parsed unwind rows.

## Dependencies
It requires the `arm` feature, `yaml2obj`, LLDB minidump loading, and Breakpad symbol parsing for ARM register rules.

## Integration Points
It integrates Breakpad `STACK CFI` parsing with LLDB's architecture-specific unwind-plan representation for ARM.

## Risks
Register numbering and DWARF-expression rendering are architecture-sensitive. Formatting changes in `image show-unwind` can require updates even if the unwind semantics remain correct.

## Test and Build Signals
The `CHECK` lines expect two unwind rows: an initial CFA based on `r13` with `pc` from `r14`, followed by a row restoring `r7` and `pc` from stack dereferences.
