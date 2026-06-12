# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/sync_fetch_and_nand_8.S

## Purpose
Instantiates the ARM `64-bit` legacy `__sync_fetch_and_nand` helper.

## Important APIs/Data Structures
Generates `__sync_fetch_and_nand` through `SYNC_OP_8`. The local operation macro is `nand_8`.

## Control Flow
The file defines the `nand` operation body and delegates the exclusive-load/store retry loop to `sync-ops.h`. The generated routine returns the pre-update memory value while storing the computed result.

## Dependencies
Includes `sync-ops.h`. It depends on the barrier and exclusive-access macros from `sync-ops.h`.

## Integration Points
This is selected when compiler output or libgcc-compatible code references the legacy `__sync_fetch_and_*` builtin for ARM.

## Risks
Risks are operation semantics for `nand`, retry-loop progress under contention, and memory-order strength. This 64-bit variant is compiled out for M-profile targets in this file, so build coverage must verify that guard.

## Test/Build Signals
Build signals are assembler acceptance with the included macro expansion and symbol presence for `__sync_fetch_and_nand`. Runtime tests should compare returned old values, final stored values, and barrier behavior under multi-threaded contention.

## Source Notes
This report is based on the listed file only. The file has 26 source lines. Exported or macro-level symbols detected here: none declared in this file. Includes detected here: `sync-ops.h`.
