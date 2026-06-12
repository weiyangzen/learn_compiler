# Research: sources/llvm-project/flang/lib/Lower/Runtime.cpp

## Purpose

`Runtime.cpp` lowers a focused set of Fortran statements and pointer association operations into calls to Flang runtime entry points. In this subset it handles `STOP`, `ERROR STOP`, `FAIL IMAGE`, `PAUSE`, pointer association, pointer remapping, and pointer lower-bound association. Several coarray synchronization/event operations are present as TODOs.

The file also centralizes no-return terminator behavior so runtime calls that do not return close the current FIR/OpenMP/OpenACC region correctly.

## Important APIs and Data Structures

- `genStopStatement` lowers `STOP` and `ERROR STOP`, including optional integer/character stop code and optional `QUIET`.
- `genFailImageStatement` lowers `FAIL IMAGE`.
- `genPauseStatement` lowers `PAUSE`, preserving the fact that execution may resume.
- `genPointerAssociate`, `genPointerAssociateRemapping`, and `genPointerAssociateLowerBounds` emit calls into pointer runtime APIs.
- `genNotifyWaitStatement`, `genEventPostStatement`, `genEventWaitStatement`, `genLockStatement`, and `genUnlockStatement` are TODO placeholders for coarray runtime support.
- Internal `genUnreachable` emits the correct terminator after no-return calls, choosing OpenMP, OpenACC, or plain FIR termination based on context.

## Control Flow

`genStopStatement` determines whether the statement is `ERROR STOP`, lowers the optional stop code expression, dispatches to text or integer runtime variants, appends the error-stop boolean, lowers or defaults the `QUIET` argument, emits the runtime call, and terminates the block if it is still unterminated. Character stop codes pass address and length; scalar values are converted to the callee input type.

`genUnreachable` inspects the parent dialect of the current block. In OpenMP regions it emits an OpenMP terminator, inside OpenACC compute constructs it emits an OpenACC terminator, and otherwise it emits `fir.unreachable`. It then splits the current block and moves insertion to the new block so subsequent lowering can continue structurally.

`genFailImageStatement` always calls the runtime and then emits no-return handling. `genPauseStatement` selects text, integer, or no-argument runtime variants and deliberately emits no terminator. Pointer association helpers fetch the appropriate runtime function, create typed arguments, and emit `fir.call`.

## Dependencies

The file depends on `AbstractConverter`, lowering bridge support for OpenMP/OpenACC terminators, `StatementContext`, FIR builder/runtime builder utilities, parser statement nodes, semantic expression extraction, runtime key headers for stop, pointer, random/time/misc facilities, MIF/FIR dialect support, and MLIR OpenMP/OpenACC dialects.

It uses `fir::runtime::getRuntimeFunc` and `fir::runtime::createArguments` to keep runtime call signatures consistent with runtime interface definitions.

## Integration Points

- Statement lowering calls these functions when encountering stop-like, pause, fail-image, and pointer association statements.
- OpenMP and OpenACC lowering interact through `genUnreachable`, which must terminate nested directive regions with dialect-appropriate terminators.
- Runtime function declarations are materialized in the current MLIR module by `getRuntimeFunc`.
- Pointer remapping passes source filename and line number to runtime diagnostics using FIR factory location helpers.

## Risks

No-return handling is context-sensitive. Emitting the wrong terminator inside OpenMP or OpenACC regions would create invalid MLIR, while failing to split the block could leave later lowering with an invalid insertion point.

`genStopStatement` depends on expression lowering returning either `fir::CharBoxValue` or `fir::UnboxedValue`; unexpected extended values fatal. Operand ordering is tied to the runtime function signatures, especially when character stop codes produce two operands before the error/quiet flags.

Coarray event, lock, and notify-wait statements are TODOs, so programs using these statements cannot lower through this file yet. `PAUSE` is intentionally non-terminating, which differs from `STOP` and must remain visible in tests.

## Test and Build Signals

Tests should verify `STOP`, `ERROR STOP`, absent stop code defaults, integer stop codes, character stop codes with length, `QUIET` expressions, no-return terminators in plain FIR, OpenMP regions, and OpenACC compute regions. `FAIL IMAGE` should show a runtime call followed by no-return handling.

`PAUSE` tests should check no-argument, integer, and character variants and confirm no unreachable terminator is emitted. Pointer tests should cover simple association, remapping with source location arguments, lower-bound association, and monomorphic versus polymorphic remapping entry points. TODO tests should continue expecting unsupported coarray runtime diagnostics.
