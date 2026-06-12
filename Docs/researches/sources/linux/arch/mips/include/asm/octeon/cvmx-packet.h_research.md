# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-packet.h

## Purpose
This header defines the canonical Octeon packet buffer pointer representation. It is a minimal data-layout contract used by packet I/O code to interpret or construct hardware-owned buffer descriptors.

## Important APIs/data structures
- `union cvmx_buf_ptr`: the only exported structure in the file.
- `cvmx_buf_ptr.ptr`: raw pointer view for software use.
- `cvmx_buf_ptr.u64`: packed 64-bit scalar view for register, descriptor, or memory transport.
- `cvmx_buf_ptr.s`: bitfield view with:
  - `addr`: 40-bit address of the first byte of payload, not the buffer origin.
  - `size`: 16-bit segment length in bytes.
  - `pool`: 3-bit FPA/free-pool identifier.
  - `back`: 4-bit cache-line back offset to recover the actual buffer start.
  - `i`: inversion flag for the overall packet free policy, documented as cleared by hardware on inbound packets.

## Control flow
There is no executable logic in this file. The implied data flow is:
1. Hardware or software fills a packed buffer pointer.
2. Consumers decode `addr`, `size`, `pool`, and `back` to locate packet data and manage ownership.
3. Free-path code can reconstruct the original allocation base using `addr` plus `back`, then return the buffer to `pool`.
4. Packet assembly code can set `i` when it needs to override the default free behavior for the full packet chain.

## Dependencies
- Requires `uint64_t`.
- Depends on `__BIG_ENDIAN_BITFIELD` for correct in-memory field ordering.
- Assumes the surrounding codebase defines the FPA/buffer-pool semantics and cache-line size expectations referenced by the `back` comment.

## Integration points
- Used by packet receive/transmit paths, especially code that interprets Octeon work queue entries or scatter/gather descriptors.
- Integrates with free-pool allocators via the `pool` field.
- Integrates with low-level DMA and packet-ring code that transports the packed `u64` form through hardware-owned memory.

## Risks
- The structure mixes a raw pointer and packed bitfield representation, so code must avoid assuming host pointer width or host endianness beyond the intended Octeon environment.
- Misinterpreting `addr` as the allocation base instead of payload base will break free-path logic.
- The `back` field is documented in cache lines, not bytes; callers that ignore that unit will compute the wrong buffer origin.
- This file provides no helper functions, so every caller must encode/decode fields correctly on its own.

## Test/build signals
- Build signal: the header is trivial and should compile in any environment with `uint64_t` and the endianness macro.
- Test signal: packet-buffer round-trip tests should verify that packing and unpacking preserve `addr`, `size`, `pool`, `back`, and `i`.
- Test signal: runtime packet free/recycle tests are especially important because `addr` and `back` together define ownership recovery.
