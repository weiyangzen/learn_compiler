# Research: sources/linux/arch/powerpc/kernel/vdso/cacheflush.S

## Purpose
This file exports the vDSO routine `__kernel_sync_dicache`, allowing user space to request a data-cache flush plus instruction-cache invalidation over an address range using kernel-provided, architecture-aware code.

## Important APIs/Data Structures
- `V_FUNCTION_BEGIN(__kernel_sync_dicache)` defines the exported vDSO symbol.
- `get_datapage` retrieves `vdso_u_arch_data` for cache geometry on PPC64.
- Feature fixup sections allow a coherent-icache fast path.
- Uses cache block size/log block size fields from the datapage (`CFG_DCACHE_*`, `CFG_ICACHE_*`).

## Control Flow
The function first checks whether the platform has a coherent icache and can take the short path. Otherwise it computes aligned start/end ranges, iterates over data-cache lines with `dcbst`, issues `sync`, then iterates over instruction-cache lines with `icbi`, and finishes with `isync`. PPC64 reads block sizes from the datapage; 32-bit uses compile-time cache constants.

## Dependencies
- PowerPC assembly and vDSO macros.
- Shared architecture datapage layout.
- CPU feature fixup infrastructure referenced by the surrounding linker scripts and `vdso.c`.

## Integration Points
- Exported from the vDSO for user-mode code loaders, JITs, or runtime patchers needing icache coherence.
- Consumed as part of the vDSO image linked by the vDSO Makefile and linker scripts.

## Risks
- Cache maintenance correctness is hardware-sensitive; wrong block-size math or ordering barriers would produce stale instruction execution.
- The coherent-icache fast path relies on feature fixups being applied correctly at boot.

## Test/Build Signals
- Pure assembly, linked only into the vDSO images.
- Practical validation comes from runtime code-generation scenarios succeeding without stale-icache failures.
