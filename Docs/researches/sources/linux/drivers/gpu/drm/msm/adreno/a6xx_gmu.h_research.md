# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_gmu.h

## Purpose

This header defines the shared GMU contract for A6xx-family Adreno GPUs. It provides the GMU state structure, BO descriptors, RPMh/bandwidth table limits, GMU idle and boot-state constants, MMIO access helpers, OOB request identifiers, and external entry points used by GPU, HFI, PM, and crash-state code.

## Important APIs/Data Structures

- `struct a6xx_gmu_bo` describes GMU-visible GEM allocations with CPU virtual address, size, and GMU IOVA.
- `struct a6xx_bcm` describes Bus Clock Manager vote metadata used by RPMh bandwidth table construction.
- `struct a6xx_gmu` is the central GMU object embedded in `struct a6xx_gpu`; it stores device pointers, lock, VM, MMIO/RSCC bases, IRQs, power domains, BOs, clocks, frequency/bandwidth vote tables, HFI queues, firmware state flags, QMP, and HFI bandwidth table pointer.
- Constants define GMU boot mode (`GMU_WARM_BOOT`, `GMU_COLD_BOOT`), GMU idle-management levels (`GMU_IDLE_STATE_ACTIVE`, `SPTP`, `IFPC`), and resource table maxima (`GMU_MAX_GX_FREQS`, `GMU_MAX_CX_FREQS`, `GMU_MAX_BCMS`).
- `enum a6xx_gmu_oob_state` defines direct CPU-to-GMU requests for boot/slumber, GPU register access, DCVS, and perf-counter protection.
- Inline helpers `gmu_read()`, `gmu_write()`, `gmu_write_bulk()`, `gmu_rmw()`, `gmu_read64()`, `gmu_read_rscc()`, and `gmu_write_rscc()` centralize GMU and RSCC register access.

## Control Flow

- The header itself is declarative, but it shapes the GMU lifecycle used by `a6xx_gmu.c`: initialize `struct a6xx_gmu`, map GMU MMIO, allocate BOs, start firmware/HFI, service OOB handshakes, and eventually stop/remove.
- MMIO access adjusts GPU-register-based offsets through `GMU_BYTE_OFFSET()`, allowing call sites to use register definitions from the shared GPU/GMU XML space while addressing the GMU resource mapping.
- Polling macros wrap `readl_poll_timeout()` and `readl_poll_timeout_atomic()` so GMU code can wait on firmware, OOB, RSCC, and fence state without duplicating offset arithmetic.
- OOB requests follow the documented set/ack/clear protocol: write a request bit, wait for GMU acknowledgement, then clear the acknowledgement/request state.

## Dependencies

- Linux completion, interrupt, notifier, iopoll, and Qualcomm AOSS/QMP headers.
- MSM/Adreno local contracts from `msm_drv.h`, `adreno_gpu.h`, and `a6xx_hfi.h`.
- Register identifiers used by inline accessors are supplied by implementation files including the GMU XML header.

## Integration Points

- `a6xx_gpu.h` embeds `struct a6xx_gmu` inside `struct a6xx_gpu` and exposes GPU-level wrappers that call GMU APIs.
- `a6xx_gmu.c` implements the lifecycle functions declared here, including resume/stop/init/remove, OOB handling, idle checks, SPTPRAC control, and sysprof setup.
- `a6xx_hfi.c` uses the HFI queue declarations and HFI lifecycle prototypes.
- `a6xx_gpu_state.c` relies on `a6xx_gmu_sptprac_is_on()` and GMU fields to decide whether crashdump and GMU snapshot data are accessible.
- Device power management uses `pd_nb`/`pd_gate`, `gxpd`, `cxpd`, and status bits to coordinate recovery and domain-collapse observation.

## Risks

- The offset helper assumes register IDs are GPU-base word offsets and that `mmio_offset` is correct. Bad resource start arithmetic will redirect all GMU MMIO accesses.
- `struct a6xx_gmu` mixes hardware lifetime, firmware state, tables, and diagnostic buffers. Any layout or field semantic change affects PM, HFI, state capture, and devfreq.
- Status bits are packed into one `unsigned long`; new flags must avoid collisions with `GMU_STATUS_FW_START`, `PDC_SLEEP`, `OOB_PERF_SET`, and `SECURE_INIT`.
- OOB enum ordering is ABI-like inside the driver because `a6xx_gmu.c` indexes a bit table by enum value.
- The fixed array limits must remain large enough for supported OPP/BCM tables; truncation changes firmware votes.

## Test/Build Signals

- Build signal: all users should compile against this header without duplicate structure definitions or missing HFI/Adreno types.
- Static review signal: new GMU register access should use the inline helpers instead of open-coding offset conversion.
- Runtime signal: if `gmu->initialized` is false, public power-state helpers return conservative values for diagnostic callers.
- PM/debug signal: OOB and status-bit users should be exercised by boot, suspend/resume, devfreq, sysprof activation, and crash-state capture.
