# Research: sources/linux/arch/alpha/lib/ev6-csum_ipv6_magic.S

## Purpose
Provides the EV6-tuned assembly implementation of `csum_ipv6_magic`, with scheduling and misalignment handling optimized for Alpha 21264.

## Important APIs/Data Structures
- Exported symbol: `csum_ipv6_magic`.
- Explicit manipulation of `len`, `proto`, source address words, destination address words, and incoming checksum.

## Control Flow
The function loads and reconstructs the misaligned source and destination IPv6 addresses, byte-swaps and packs `len` and `proto`, accumulates everything into a wide checksum, then folds the result via the same conceptual steps as `checksum.c` before complementing and returning it.

## Dependencies
- Linux export support.
- EV6-specific scheduling assumptions and instruction timing.

## Integration Points
- Selected instead of the generic assembly routine in EV6 builds.
- Called by IPv6 transport checksum paths.

## Risks
- The comments document hand-tuned scheduling, so even semantically neutral edits may affect performance or correctness.
- Arithmetic and byte-order logic are dense and difficult to review.

## Test/Build Signals
- Build selects this file under EV6 configuration.
- Runtime validation is correct IPv6 pseudo-header checksums and no regressions relative to the generic implementation.
