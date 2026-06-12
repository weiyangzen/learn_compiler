# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_gpu_state.c

## Purpose

This file captures and prints A6xx/A7xx GPU crash state for devcoredumps and debug output. It collects generic Adreno state, GMU registers and buffers, GPU register ranges, indexed CP banks, shader blocks, clusters, DBGAHB data, debug buses, VBIF/CX debug buses, and HFI queue history, using either direct CPU reads or the CP crashdumper when GPU memory access is safe.

## Important APIs/Data Structures

- `struct a6xx_gpu_state` extends `struct msm_gpu_state` with arrays of captured objects for GMU registers, GPU registers, shaders, clusters, DBGAHB clusters, indexed registers, debugbus data, VBIF/CX debugbus data, GMU BO snapshots, HFI queue history, and allocator-owned object lists.
- `struct a6xx_gpu_state_obj` pairs a table handle with captured `u32` data and optional runtime count.
- `struct a6xx_crashdumper` describes the 1 MiB crashdump scratch BO used to run CP read scripts.
- `CRASHDUMP_WRITE()`, `CRASHDUMP_READ()`, and `CRASHDUMP_FINI()` build the CP crashdump command stream.
- Public APIs are `a6xx_gpu_state_get()`, `a6xx_gpu_state_put()`, and `a6xx_show()`.
- `state_kcalloc()` and `state_kmemdup()` centralize allocations so `a6xx_gpu_state_destroy()` can free captured arrays through one list.

## Control Flow

- `a6xx_gpu_state_get()` allocates state, calls `adreno_gpu_state_get()`, snapshots GMU registers/BOs/HFI history for full GMU devices, returns early if GX is off, halts SQE, captures indexed registers, checks whether the SMMU is stalled, optionally initializes the crashdumper, then captures generation-specific registers, shader blocks, clusters, DBGAHB clusters, post-crashdumper registers, optional debugbus data, and the initialized flag.
- Crashdumper capture allocates a scratch BO, writes a script into the first 8 KiB, directs output after `A6XX_CD_DATA_OFFSET`, programs `REG_A6XX_CP_CRASH_DUMP_SCRIPT_BASE`, starts `REG_A6XX_CP_CRASH_DUMP_CNTL`, waits for completion, and copies the output into state-owned memory.
- If the SMMU is stalled or hardware needs initialization, the file avoids crashdumper use and falls back to direct AHB register reads for the accessible subsets.
- A6xx capture uses static tables from `a6xx_gpu_state.h`; A7xx capture selects Gen7 snapshot tables from `adreno_gen7_0_0_snapshot.h`, `adreno_gen7_2_0_snapshot.h`, or `adreno_gen7_9_0_snapshot.h`.
- Debugbus capture programs GX debugbus routing registers, optionally maps `cx_dbgc`, reads selected GX/GBIF/CX blocks, and captures legacy VBIF debugbus on non-GBIF devices.
- `a6xx_show()` prints a YAML-like report: generic Adreno state, GMU log/HFI/debug BOs, HFI queue history, register dumps, GMU registers, indexed banks, shader blocks, clusters, DBGAHB clusters, and debugbus data. Binary blocks are encoded through ASCII85.

## Dependencies

- Local GPU/GMU headers: `a6xx_gpu.h`, `a6xx_gmu.h`, `a6xx_gpu_state.h`, and `a6xx_gmu.xml.h`.
- Gen7 snapshot table headers included directly by this file.
- MSM GEM helpers for crashdump BO allocation and release, Adreno generic state capture/printing helpers, and DRM printer APIs.
- Linux `ascii85` encoding and low-level MMIO/platform resource APIs for CX debugbus mapping.

## Integration Points

- `a6xx_gpu.c` exposes this file through GPU function-table hooks when `CONFIG_DRM_MSM_GPU_STATE` is enabled.
- The hang/fault recovery path depends on this capture preserving state before reset or domain collapse destroys evidence.
- `a6xx_gmu.c` supplies GMU memory objects and HFI queue history that this file snapshots.
- `a6xx_gpu_state.h` is the authoritative source of register/debugbus/shader/cluster tables consumed here.
- The SMMU fault handler path affects capture mode: stalled translation prevents crashdumper memory writes, so direct reads are used instead.

## Risks

- Crashdumper scripts must fit in the 8 KiB script region and data must fit in `A6XX_CD_DATA_SIZE`; oversized tables are guarded by `WARN_ON()` but silently skip useful data.
- Capturing while GX is off, SPTPRAC is off, or the SMMU is stalled limits data availability; callers must interpret incomplete reports correctly.
- A7xx table selection uses `BUG_ON()` for unsupported families, so new generations require explicit snapshot table support.
- Debugbus capture changes hardware selector registers and temporarily maps resources; missing restoration or bad resource names can disrupt diagnostics.
- Indexed CP mempool capture temporarily modifies CP chicken/debug controls and mempool size; ordering mistakes can make dumps inconsistent.
- `print_ascii85()` suppresses all-zero data, so absence of a data block in output can mean either all-zero capture or unavailable capture depending on context.

## Test/Build Signals

- Build signal: `CONFIG_DRM_MSM_GPU_STATE` must resolve all Gen7 snapshot symbols, register names, and Adreno show/state helpers.
- Runtime signal: a devcoredump should include `gpu-initialized`, `gmu-log`, `gmu-hfi`, `registers`, `registers-gmu`, `indexed-registers`, `shader-blocks`, `clusters`, and `debugbus` sections where hardware state permits.
- Fault signal: an SMMU-stalled dump should still include AHB-accessible registers without trying to run the crashdumper.
- Generation signal: A6xx and A7xx devices should select distinct register, shader, cluster, DBGAHB, and debugbus capture paths.
- Memory signal: `a6xx_gpu_state_put()` should free GMU BO copies, state allocation list entries, generic Adreno state, and the wrapper object without leaks.
