# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/prefer-debug-over-eh-frame.s

## Purpose
Assembly fixture for choosing `.debug_frame` unwind data over `.eh_frame` when both are present.

## Important APIs/Data Structures
Uses `.cfi_sections .eh_frame, .debug_frame` and defines `bar`, `foo`, and `asm_main` with normal frame CFI.

## Control Flow
Parent tests assemble and link the object, then verify LLDB chooses the preferred debug-frame unwind information for the stack walk.

## Dependencies
Depends on assembler emission of both CFI sections and LLDB unwind source priority logic.

## Integration Points
Covers the policy layer that selects among available unwind plans.

## Risks
If priority changes, LLDB may use less accurate runtime `.eh_frame` data instead of debug-frame data expected by the test.

## Test/Build Signals
No local RUN lines; parent unwind checks observe the selected unwind plan/result.
