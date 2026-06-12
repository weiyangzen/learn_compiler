# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/df_v3_6.c

## Purpose
Implements Data Fabric 3.6 support for AMDGPU. Beyond basic DF setup, channel decoding, broadcast mode, clock gating, and RAS poison-mode query, this generation adds fabric indirect configuration access (FICA), sysfs-visible DF performance counter availability, and performance-monitor counter allocation/start/stop/read logic.

## Important APIs/Data Structures
- `df_v3_6_funcs` is the exported `struct amdgpu_df_funcs` table for DF 3.6 hardware.
- `df_v3_6_channel_number[]` maps `IntLvNumChan` encodings to physical HBM channel counts.
- `DF_V3_6_MAX_COUNTERS`, `DF_V3_6_GET_EVENT`, `DF_V3_6_GET_INSTANCE`, `DF_V3_6_GET_UNITMASK`, `DF_V3_6_PERFMON_OVERFLOW`, and `DEFERRED_ARM_MASK` define local PMC config handling.
- `df_cntr_avail` is a sysfs device attribute created by `df_v3_6_sw_init()` to expose currently unassigned DF perfmon counters.
- `df_v3_6_get_fica()` and `df_v3_6_set_fica()` perform indirect fabric register reads/writes through NBIO PCIe index/data windows.
- PMC helpers manage `adev->df_perfmon_config_assign_mask[]`, map logical counter indexes to `smnPerfMonCtl/CtrLo/Hi4..7`, compute control register values from event/unitmask/instance config, and arm counters with retry/deferred handling.

## Control Flow
Software init creates the `df_cntr_avail` sysfs file, clears all DF perfmon assignment masks, and calls `df_v3_6_query_hashes()`. Hash query resets all hash flags, then for Arcturus or Aldebaran with specific channel encodings, reads `DfGlobalCtrl` hash interleave fields for 64K, 2M, and 1G modes.

FICA and perfmon register accesses lock `adev->reg.pcie.lock`, program the NBIO-provided PCIe index offset with an SMN register address, and read or write through the paired data offset. Perfmon low/high register pairs are accessed under the same lock to preserve the DF finite-state machine. Arming writes control low/high values, reads them back, and retries every 100 microseconds up to 1 millisecond; a failed arm records the counter as deferred.

PMC start first allocates a free counter when `is_add` is set. Otherwise, for Vega20 and Arcturus, it calculates control addresses and values from the perf config and attempts to arm the counter. PMC stop writes the same control register with the enable bit cleared and optionally resets/releases the counter. Count retrieval resolves counter addresses, attempts to rearm deferred counters, reads low/high count registers, combines them into a 64-bit value, and suppresses overflow sentinel values.

DF service callbacks also provide broadcast-mode toggling, framebuffer channel decoding with Aldebaran-specific register selection, HBM channel mapping, MGCG programming under broadcast mode, clock-gating state readback, and poison-mode detection from four hardware assert mask fields.

## Dependencies
- Core AMDGPU state: `adev->df`, `adev->df_perfmon_config_assign_mask`, `adev->asic_type`, `adev->reg.pcie.lock`, `adev->nbio.funcs`, `adev->dev`, and `adev->cg_flags`.
- Generated DF 3.6 register headers for offsets, defaults, masks, shifts, and SMN perfmon addresses.
- SOC15 and raw MMIO helpers: `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, `REG_GET_FIELD`.
- Kernel sysfs/device helpers: `DEVICE_ATTR`, `device_create_file`, `device_remove_file`, `sysfs_emit`, and `dev_get_drvdata`.
- Timing and synchronization helpers: `spin_lock_irqsave`, `spin_unlock_irqrestore`, and `udelay`.

## Integration Points
- ASIC discovery/setup assigns `df_v3_6_funcs` to `adev->df.funcs` for relevant DF 3.6 ASICs.
- Perf tooling reaches the PMC callbacks through AMDGPU DF function pointers and observes availability through `df_cntr_avail`.
- RAS code can call `.query_ras_poison_mode` to determine whether DF poison response masks are consistently enabled.
- Memory topology and hashing state consumers use `.get_fb_channel_number`, `.get_hbm_channel_number`, and `adev->df.hash_status`.
- FICA accessors expose indirect fabric register access through the common DF function table.

## Risks
- The PCIe index/data path is shared state and must remain locked across paired accesses; splitting or reordering reads/writes can corrupt indirect access sequencing.
- PMC config assignment masks store both config identity and deferred state. Mask comparisons intentionally ignore high config bits, so changes to config encoding can create collisions or stale counter ownership.
- Counter support is limited to `CHIP_VEGA20` and `CHIP_ARCTURUS` in the start/stop/read switch statements; other ASICs silently no-op.
- Sysfs file lifetime depends on `adev->dev->kobj.sd`; teardown changes can leak attributes or remove uncreated files.
- Poison-mode query returns false on inconsistent hardware assert masks after warning, so callers treat inconsistent state as poison mode disabled.
- Aldebaran uses a different register and mask for channel decoding; applying the generic path would report wrong topology.

## Test/Build Signals
- Build signals include generated DF 3.6 register header availability, valid `amdgpu_df_funcs` members, and sysfs/device API compatibility.
- Runtime init should create `/sys/.../df_cntr_avail` and report a count matching free entries in `adev->df_perfmon_config_assign_mask`.
- PMC tests should allocate up to four counters, reject a fifth with `-ENOSPC`, start/stop counters on Vega20/Arcturus, handle deferred arm retry, and return non-overflow counts.
- RAS tests should cover all-on, all-off, and mixed hardware assert masks and verify the warning path for mixed state.
- Clock-gating tests should confirm MGCG field programming in broadcast mode and correct state flag reporting.
