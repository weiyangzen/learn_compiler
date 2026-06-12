# Research: sources/linux/arch/powerpc/include/asm/archrandom.h

## Purpose
Declares the architecture hooks for PowerPC random and random-seed retrieval. It intentionally exposes no generic `arch_get_random_longs()` implementation in this header.

## Important APIs/Data Structures
`arch_get_random_longs()` is an inline stub that always returns 0, `arch_get_random_seed_longs()` is declared for out-of-line implementation, and `pnv_get_random_long()` is declared only under `CONFIG_PPC_POWERNV`.

## Control Flow
Callers first hit the inline `arch_get_random_longs()` stub, which advertises that no direct architectural long-source is available through this path. Seed retrieval and PowerNV-specific long retrieval are delegated to platform code linked elsewhere.

## Dependencies
Depends on the kernel random subsystem interfaces and, optionally, PowerNV platform support. The actual entropy source lives outside this header.

## Integration Points
Integrates with generic randomness code by satisfying the architecture header contract. PowerNV builds can route to firmware/hardware-backed entropy through the declared platform helper.

## Risks
The always-zero inline implementation can be surprising if callers assume architecture randomness exists on all PowerPC machines. Misunderstanding the distinction between seed and non-seed hooks could reduce entropy usage or performance.

## Test/Build Signals
Build signal is successful linkage of any out-of-line `arch_get_random_seed_longs()` provider. Runtime signal is whether the random core uses the seed hook on supported systems; unsupported systems should cleanly fall back to generic entropy paths.
