# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/sync-ops.h

## Purpose
Provides the macro skeleton for ARM `__sync_fetch_and_*` read-modify-write helpers.

## Important APIs/Data Structures
Important macros are `DMB`, `MINMAX_4`, `MINMAX_8`, `SYNC_OP_4`, `SYNC_OP_8`. `SYNC_OP_4` emits a 32-bit helper around `ldrex`/`strex`; `SYNC_OP_8` emits a 64-bit helper around `ldrexd`/`strexd`; `MINMAX_4` and `MINMAX_8` implement signed/unsigned min-max selection.

## Control Flow
Each generated helper fences with `DMB`, loads the original value exclusively, computes a candidate value by invoking the operation macro, attempts the exclusive store, retries on failure, fences again, and returns the original value.

## Dependencies
Includes `../assembly.h`. It requires ARMv6 or newer for a data-memory barrier and ARM exclusive access instructions; ARMv7 uses `dmb`, while ARMv6 emits the coprocessor barrier sequence.

## Integration Points
The individual `sync_fetch_and_*_{4,8}.S` files include this header, define one operation macro, and instantiate the width-specific helper.

## Risks
Risks include unsupported architectures below ARMv6, 64-bit helpers on profiles lacking `ldrexd`/`strexd`, correct carry/borrow handling for 64-bit arithmetic, and preserving full-barrier semantics around legacy GCC `__sync` operations.

## Test/Build Signals
Build signals are successful assembly for ARMv6/ARMv7 and rejection on unsupported targets. Runtime signals are stress tests with contention verifying returned old values and final memory contents for every operation.

## Source Notes
This report is based on the listed file only. The file has 68 source lines. Exported or macro-level symbols detected here: `__sync_fetch_and_##op`. Includes detected here: `../assembly.h`.
