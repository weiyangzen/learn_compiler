# Research: sources/linux/arch/powerpc/sysdev/dcr-low.S

## Purpose
Implements indirect assembly stubs for reading and writing Device Control Registers (DCRs) by dispatching to one of 1024 per-register instruction sequences.

## Important APIs/Data Structures
Exports `__mfdcr` and `__mtdcr`. The `DCR_ACCESS_PROLOG` macro bounds-checks the requested DCR number, computes an offset into `__mfdcr_table` or `__mtdcr_table`, and branches to the appropriate `mfdcr`/`mtdcr` instruction. A bug trap is emitted for out-of-range accesses.

## Control Flow
Callers pass the DCR index in `r3`; the prolog scales it, adds the selected table base, branches through CTR when the index is below 1024, or traps and records a bug entry otherwise. The table body is generated with `.rept 1023` after the explicit DCR 0 entries.

## Dependencies
Depends on PowerPC assembly helpers, processor/bug macros, and the DCR instruction set on the target CPU.

## Integration Points
Provides the low-level implementation for generic DCR accessor APIs used by PowerPC code when native DCR access is enabled.

## Risks
The generated jump-table layout must exactly match the prolog’s scaling assumptions. Any change to the table stride or the 1024-register limit would break all accesses or the bug path.

## Test/Build Signals
Built under `CONFIG_PPC_DCR_NATIVE`. Runtime correctness is visible through successful DCR reads/writes and explicit traps for invalid indices instead of silent corruption.
