# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_df.h

## Purpose

`amdgpu_df.h` declares the small public interface used by the AMDGPU driver for the Data Fabric (DF) block. The DF block is an ASIC-level fabric component, so this header does not implement behavior directly; it defines the per-device DF state and the function-pointer table that concrete DF versions provide elsewhere.

The file is intentionally narrow. It gives `struct amdgpu_device` owners a stable way to initialize/finalize DF software and hardware state, control broadcast and clock-gating behavior, query memory-channel topology, interact with DF performance counters/FICA registers, and ask whether the DF reports a RAS poison mode.

## Important APIs And Data Structures

`struct amdgpu_df_hash_status` stores memory-hash granularity support bits:

- `hash_64k`
- `hash_2m`
- `hash_1g`

`struct amdgpu_df_funcs` is the dispatch table installed by ASIC-specific DF code. Important callbacks include:

- Lifecycle: `sw_init`, `sw_fini`, `hw_init`.
- Register/access mode controls: `enable_broadcast_mode`, `get_fica`, `set_fica`.
- Memory topology queries: `get_fb_channel_number`, `get_hbm_channel_number`.
- Power management: `update_medium_grain_clock_gating`, `get_clockgating_state`.
- RAS/ECC helpers: `enable_ecc_force_par_wr_rmw`, `query_ras_poison_mode`.
- Performance monitor counters: `pmc_start`, `pmc_stop`, `pmc_get_count`.

`struct amdgpu_df` is embedded in the broader AMDGPU device state. It holds the current `hash_status` and the selected `funcs` table.

## Control Flow

There is no executable control flow in this header. Runtime flow is indirect:

1. ASIC discovery or IP initialization code selects a DF implementation and assigns `adev->df.funcs`.
2. Device lifecycle code calls DF callbacks through that table during software init, hardware init, clock-gating transitions, RAS queries, or perf-counter operations.
3. The callback implementation updates `adev->df.hash_status` and other DF-specific hardware/software state.

The header deliberately leaves ordering rules to the caller and implementation. Callers must check that the function table and any optional callback are present before invoking optional functionality.

## Dependencies

The declarations depend on the surrounding AMDGPU type universe:

- `struct amdgpu_device` is referenced but not defined here; this header expects inclusion from files that already know the AMDGPU core device type.
- Kernel integer and boolean types such as `u32`, `u64`, `uint32_t`, `uint64_t`, and `bool` must be available through prior AMDGPU/Linux includes.
- The callback bodies live in ASIC/IP-specific DF source files outside this file.

## Integration Points

The main integration point is `adev->df`, normally embedded in `struct amdgpu_device`. Other AMDGPU subsystems can use `adev->df.funcs` to abstract DF version differences while keeping the top-level driver code independent of register layouts.

Likely consumers include:

- Clock-gating and power-management code via `update_medium_grain_clock_gating` and `get_clockgating_state`.
- RAS/ECC code via `enable_ecc_force_par_wr_rmw` and `query_ras_poison_mode`.
- Performance monitoring code via the `pmc_*` callbacks.
- Memory topology reporting or initialization via frame-buffer and HBM channel counts.
- Low-level DF register plumbing via FICA get/set callbacks.

## Risks

The largest risk is optional callback misuse. The table contains many function pointers, but the header does not encode which callbacks are mandatory for each ASIC generation. Call sites need careful null checks or strong initialization guarantees.

The API mixes `u32/u64` and `uint32_t/uint64_t` spellings. That is legal in kernel code where both are available, but it means include order must continue to provide both families of types.

The callbacks operate on hardware registers and power/RAS state. Wrong ordering relative to IP init, suspend, reset, or clock-gating transitions can cause stale register state, incorrect poison-mode reporting, or failed perf-counter programming.

## Test And Build Signals

This header is build-validated indirectly by every AMDGPU translation unit that includes it or accesses `struct amdgpu_df`. Useful compile signals are missing-type errors for `struct amdgpu_device` or integer aliases, incompatible function-pointer signatures, and missing callback assignments in DF implementations.

Runtime validation should focus on ASICs that install DF functions: driver probe/remove, suspend/resume, GPU reset recovery, clock-gating state reporting, RAS poison-mode behavior, and DF PMC start/stop/count paths. There are no local unit tests or self-checking logic in this header.
