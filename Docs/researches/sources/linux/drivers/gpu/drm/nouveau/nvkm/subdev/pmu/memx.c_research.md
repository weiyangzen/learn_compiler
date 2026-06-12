# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/memx.c

## Purpose
Builds and submits PMU MEMX memory-operation scripts, including register writes, waits, delays, and PMU process messaging.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `memx_out`, `memx_cmd`, `nvkm_memx_init`, `nvkm_memx_fini`, `nvkm_memx_wr32`, `nvkm_memx_wait`, `nvkm_memx_nsec`, `nvkm_memx_wait_vblank`, `nvkm_memx_train`, `nvkm_memx_train_result`, `nvkm_memx_block`, `nvkm_memx_unblock`.
- Static tables/objects visible in this file: none detected.
- Struct types referenced: `nvkm_memx`, `nvkm_pmu`, `nvkm_device`, `nvkm_subdev`.

## Control Flow
- `nvkm_memx_init()` starts a PMU MEMX method stream, helpers append encoded commands/data words, and `nvkm_memx_fini()` sends the script to the PMU process.
- Wait, delay, register write, and training helpers are linear script-building operations whose ordering becomes the PMU-side execution order.

## Dependencies
- Includes visible in this file: `priv.h`.
- Depends on Nouveau PMU/falcon/ACR contracts visible through local includes and the `nvkm_pmu_fwif`/`nvkm_pmu_func` tables.

## Integration Points
- Integrates as a Nouveau PMU subdevice implementation selected by chip-specific constructor symbols.
- Connects PMU firmware/falcon operations to broader GPU initialization, power management, and secure-boot/ACR flows.

## Risks
- PMU code is firmware- and register-order sensitive; an incorrect callback table, falcon binding, or ACR step can prevent firmware boot or power-management features.
- Message/script paths require exact command ordering and reply handling; failures can look like timeouts rather than obvious build errors.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for pmu operations without timeout, fault, or warning logs.
