# Research: sources/linux/lib/crypto/powerpc/sha1.h

## Purpose

`sha1.h` is the PowerPC architecture hook for SHA-1 block processing. It chooses either the SPE accelerated multi-block transform or the general PowerPC one-block transform depending on `CONFIG_SPE`.

## Important APIs and Data Structures

- SPE path: `ppc_spe_sha1_transform()` and `MAX_BYTES 2048`.
- Non-SPE path: `powerpc_sha_transform()`.
- `spe_begin()` and `spe_end()` bracket kernel SPE usage with preemption disabled.
- `sha1_blocks()` is the architecture override called by the generic SHA-1 library.

## Control Flow

With `CONFIG_SPE`, `sha1_blocks()` repeatedly chooses a bounded unit of blocks, enables SPE, calls `ppc_spe_sha1_transform()`, disables SPE, advances the data pointer, and subtracts the processed count. Without SPE, it loops one block at a time and calls `powerpc_sha_transform()`.

## Dependencies

The header depends on PowerPC SPE state helpers, preemption control, SHA-1 block-state definitions, and one of the assembly files `sha1-spe-asm.S` or `sha1-powerpc-asm.S`.

## Integration Points

Generic SHA-1 code includes this header to replace the default block compressor on PowerPC. The SPE batching policy is local to this file and shields the rest of the crypto code from SPE state management.

## Risks

The bounded SPE window is a latency tradeoff; increasing `MAX_BYTES` can hurt preemption latency. The non-SPE transform processes one block only, so the wrapper loop's decrement must be exact. The SPE path assumes `nblocks` is nonzero when called.

## Test and Build Signals

Build signals include both `CONFIG_SPE=y` and non-SPE configurations. Runtime signals include SHA-1 self-tests, digest equivalence across the `MAX_BYTES` boundary, and no preemption/SPE state warnings.
