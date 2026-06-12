# Research: sources/linux/lib/vdso/getrandom.c

## Purpose
This file implements the generic vDSO-side `getrandom()` fast path using per-thread opaque state, ChaCha20 generation, fast key erasure, and syscall fallback.

## Important APIs/Data Structures
The central functions are `memcpy_and_zero_src()`, `__cvdso_getrandom_data()`, and `__cvdso_getrandom()`. It uses `struct vdso_rng_data`, `struct vgetrandom_state`, `struct vgetrandom_opaque_params`, `CHACHA_BLOCK_SIZE`, architecture hooks `__arch_chacha20_blocks_nostack()`, `__arch_get_vdso_u_rng_data()`, and `getrandom_syscall()`.

## Control Flow
A special query call with null buffer/zero length/zero flags and `opaque_len == ~0UL` fills opaque-state mmap parameters. Normal calls validate that the opaque state does not straddle a page, flags are supported, length matches `sizeof(*state)`, and the kernel RNG is ready. If not, they fall back to the syscall. The fast path guards against reentrancy with `state->in_use`, reseeds the state key when the shared generation changes, consumes any saved batch bytes while zeroing them, emits full ChaCha blocks directly into the caller buffer, refills batch/key material for forward secrecy, and retries once if generation changes before completion.

## Dependencies
The file depends on vDSO datapage accessors, random uapi flags, mmap constants, architecture ChaCha20 and syscall hooks, memory barriers, unaligned access helpers, and page-size config.

## Integration Points
Architecture vDSO wrappers call `__cvdso_getrandom()`. The data page comes from `datastore.c`, and generation/readiness fields are maintained by kernel random code.

## Risks
Opaque state must be per-thread or externally serialized; concurrent use is not safe. Fork, memory pressure zeroing, generation changes, unsupported flags, bad state size, or RNG-not-ready conditions must reliably fall back to the syscall. Key erasure and barrier ordering protect forward secrecy and reseed synchronization.

## Test/Build Signals
Build success requires architecture getrandom hooks. Runtime signals include successful parameter discovery, syscall fallback for invalid/unready cases, and fast-path byte counts matching requested lengths up to `MAX_RW_COUNT`.
