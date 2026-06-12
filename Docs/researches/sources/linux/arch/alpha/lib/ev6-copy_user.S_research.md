# Research: sources/linux/arch/alpha/lib/ev6-copy_user.S

## Purpose
Provides the EV6-optimized `__copy_user`, balancing exception-safe user copying with more aggressive alignment handling and unrolled aligned-copy loops.

## Important APIs/Data Structures
- Exported symbol: `__copy_user`.
- Exception wrappers `EXI` and `EXO`.
- Labels defining control-flow regions: `$aligndest`, `$destaligned`, `$misquad`, `$quadaligned`, `$unroll4`, `$onequad`, `$noquads`, `$onebyteloop`, `$dirtyentry`, `$exitin`, `$exitout`.

## Control Flow
The routine first handles zero length and destination alignment. For large aligned cases it chooses between a misaligned-source quad loop and a 4x-unrolled aligned quad loop; for short copies and tails it uses a simple byte loop. Fault-prone loads and stores are wrapped in exception-table entries so any failure exits with the remaining byte count still in `$0`.

## Dependencies
- Linux export support and Alpha exception-table infrastructure.
- EV6-specific scheduling assumptions and instruction availability.

## Integration Points
- Replaces generic `__copy_user` in EV6 builds.
- Serves the same user-copy contract expected by the rest of the kernel, just with different performance characteristics.

## Risks
- The code assumes some source/destination spacing constraints in the unrolled path; comments note incorrect results if those assumptions are violated.
- The routine is both performance-critical and fault-sensitive, so maintenance risk is high.
- Separate aligned and misaligned fast paths increase corner-case surface area.

## Test/Build Signals
- Build selects this file for EV6 and emits the expected `__copy_user` export plus exception tables.
- Runtime validation is correct copy results, fault behavior, and good large-copy performance on EV6 systems.
