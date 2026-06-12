# Research: sources/linux/arch/alpha/lib/clear_user.S

## Purpose
Implements generic Alpha `__clear_user`, zeroing a user-space range while tolerating faults and returning the number of bytes left uncleared.

## Important APIs/Data Structures
- Exported symbol: `__clear_user`.
- Internal labels and exception path: `$loop`, `$tail`, `$oneword`, `$zerolength`, `$exception`.
- Macro `EX(...)`: wraps fault-prone memory operations with `__ex_table` fixups.

## Control Flow
The entry path computes length, head misalignment, bulk quadword count, and tail bytes. It first fixes a misaligned head if needed, then clears aligned blocks in unrolled 32-byte chunks, then handles the trailing bytes or partial quadword. Any fault on a load/store branches through the exception table to `$exception`, and the live byte-count register `$0` is intentionally updated only after successful stores so the return value reports remaining bytes accurately.

## Dependencies
- Alpha exception-table conventions and Linux export support.
- User-access fault fixup infrastructure via the emitted `__ex_table` records.

## Integration Points
- Used by generic user-copy and zeroing paths that need Alpha-specific exception-safe semantics.
- Return-value convention integrates with higher-level user-access helpers expecting leftover-byte counts.

## Risks
- Fault accounting depends on careful register-update ordering; small edits can break ABI-visible semantics.
- The assembly uses multiple alignment and masking cases, so tail handling is a common bug surface.

## Test/Build Signals
- Build exports `__clear_user` and assembles exception-table entries.
- Runtime validation includes correct leftover counts on faulting user ranges and successful clearing on accessible memory.
