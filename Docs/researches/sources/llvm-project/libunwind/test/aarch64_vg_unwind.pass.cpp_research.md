# Research: sources/llvm-project/libunwind/test/aarch64_vg_unwind.pass.cpp

## Purpose

This test verifies AArch64 unwinding of the VG register used by scalable vector/SME metadata. It mimics SVE/SME unwind information through CFI escapes without requiring hardware support.

## Important APIs and Data Structures

The test uses `unw_context_t`, `unw_cursor_t`, `unw_getcontext`, `unw_init_local`, `unw_step`, and `unw_get_reg`. It treats DWARF register number `46` as `VG_REGNUM` and checks expected VG values across nested frames.

## Control Flow

`main` calls `foo`, `foo` emits CFI setting previous VG to 2 and W21 from VG, `bar` emits CFI setting previous VG to 8, then `qux` calls `baz`. `baz` initializes a cursor and steps through frames, checking the recovered VG sequence for `qux`, `bar`, `foo`, and `main`.

## Dependencies

The test requires an AArch64 target and excludes Windows. It depends on libunwind's DWARF expression evaluator understanding the CFI escape opcodes and the AArch64 VG register mapping.

## Integration Points

It exercises the DWARF parser, AArch64 register abstraction, and `unw_get_reg` path for scalable-vector state. It also validates behavior relevant to SME comments in the AArch64 save/restore assembly.

## Risks

The encoded `.cfi_escape` bytes are brittle and tied to DWARF/AArch64 register numbering. Apple system libunwind is marked expected-fail, indicating implementation differences. A parser change can pass ordinary registers while still breaking VG.

## Test and Build Signals

Passing exits with status 0 after all expected VG values match. Failure signals include a nonzero exit from mismatch, unsupported target filtering, or CFI assembly rejection.
