# Research: sources/linux/arch/sparc/lib/memset.S

## Purpose
Implements SPARC assembly for `memset` and `__bzero`, including fault-tolerant zeroing behavior used by clear-user style callers. The file focuses on high-throughput block stores plus exception recovery when touching faulting addresses.

## Important APIs/Data Structures
- Exported symbols: `memset`, `__bzero`.
- Exception-handling macros: `EX`, `STORE`, `STORE_LAST`, `ZERO_BIG_BLOCK`, `ZERO_LAST_BLOCKS`.
- Uses `__ex_table` and `.fixup` sections to redirect store faults into short recovery handlers.
- Register `g4` distinguishes `memset` return semantics from `__bzero` return semantics.

## Control Flow
- `memset` expands the input byte into a repeated word pattern, then falls into the common zero/fill engine with `%o1` repurposed as remaining length.
- Small sizes use byte and halfword stores through `EX` wrappers.
- Larger sizes align the destination, emit an optional 32-bit store, then run unrolled 128-byte and trailing 64-byte block stores.
- Tail handling emits 4-byte, 2-byte, and 1-byte stores as needed.
- Fixup handlers convert a faulting store sequence into a residual-byte return, allowing clear-user style users to observe short completion instead of crashing.

## Dependencies
- Includes `<linux/export.h>` and `<asm/ptrace.h>`.
- Depends on SPARC exception table machinery and linker sections for recovery metadata.

## Integration Points
- Backs generic kernel `memset`/`bzero` calls on SPARC.
- Exception-table integration makes this file relevant to user-memory clearing and fault-restart paths, not just pure kernel memory fills.

## Risks
- The fixup arithmetic is tightly coupled to macro layout; changing store ordering without updating `.fixup` logic will break residual counts.
- Shared code between `memset` and `__bzero` is register-fragile and relies on implicit calling-contract details.

## Test/Build Signals
- Both main entry points are exported.
- The explicit `.fixup` and `__ex_table` sections are strong signals that build correctness is not enough; runtime fault-injection behavior matters too.
