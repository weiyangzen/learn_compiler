# Research: sources/llvm-project/libunwind/test/bad_unwind_info.pass.cpp

## Purpose

This test ensures libunwind fails gracefully rather than crashing when CFI points to invalid saved return-address state.

## Important APIs and Data Structures

It uses naked architecture-specific functions, inline CFI directives, `unw_context_t`, `unw_cursor_t`, `unw_getcontext`, `unw_init_local`, and `unw_step`.

## Control Flow

`bad_unwind_info` corrupts or misdescribes the return address on AArch64, s390x, or x86_64, then calls `stepper`. `stepper` initializes a cursor, confirms stepping to `bad_unwind_info` succeeds, then confirms stepping past it fails or ends without a crash.

## Dependencies

The test is limited to AArch64, s390x, and x86_64 non-Windows/non-Apple targets. It excludes GCC and MSAN because naked functions or inline assembly are unsupported/incompatible.

## Integration Points

It exercises DWARF CFI interpretation, signal-frame heuristics on Linux AArch64, and cursor error handling in `unw_step`.

## Risks

The intentionally invalid CFI is architecture-specific and may be optimized or assembled differently. A false success beyond the bad frame could hide unsafe memory reads.

## Test and Build Signals

Passing means the second `unw_step` returns nonpositive without a process crash. Crashes, assertion failures, or unsupported assembly indicate regressions.
