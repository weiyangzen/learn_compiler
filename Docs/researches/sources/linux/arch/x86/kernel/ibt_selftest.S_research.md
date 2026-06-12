# Research: sources/linux/arch/x86/kernel/ibt_selftest.S

## Purpose
Provides a tiny assembly self-test target for Intel Indirect Branch Tracking (IBT). It deliberately exposes one function entry without `ENDBR` and one normal function entry so higher-level self-test code can verify that CET/IBT enforcement distinguishes legal and illegal indirect targets.

## Important APIs/Data Structures
- `ibt_selftest_noendbr` is an intentionally invalid indirect branch target because it omits `ENDBR`.
- `ibt_selftest` is the normal exported function entry that includes the usual function prologue sequence expected by the kernel build.

## Control Flow
There is no complex runtime logic. The file exists so another test harness can attempt indirect control transfers to both symbols and observe whether the CPU/kernel IBT configuration accepts the valid entry and rejects the missing-`ENDBR` case.

## Dependencies
Depends only on standard x86 asm linkage macros and on external self-test code elsewhere in the tree to call these symbols.

## Integration Points
This file is purely a test fixture used by CET/IBT validation logic. It does not participate in production control flow except when a self-test explicitly branches to it.

## Risks
The only real risk is mismatch between the assembler macros and the intended instruction bytes, which would invalidate the self-test. Because the meaningful behavior is in the harness outside this subset, the local file alone cannot prove when or how the test runs.

## Test/Build Signals
Build signals are successful assembly of one entry with and one without `ENDBR`. Runtime signal is external: IBT self-tests should observe a control-protection failure for the no-`ENDBR` target and success for the proper entry.
