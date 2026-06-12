# Research: sources/linux/drivers/accel/habanalabs/goya/goya_coresight.c

## Purpose
`goya_coresight.c` implements Goya’s debug and trace control path. It translates generic HabanaLabs debug operations into register programming for CoreSight STM, ETF, ETR, funnel, bus monitor (BMON), and SPMU blocks, and it provides a reset-oriented helper to halt active trace sinks.

## Important APIs/data structures
- Register-base lookup tables:
  - `debug_stm_regs`, `debug_etf_regs`, `debug_funnel_regs`, `debug_bmon_regs`, `debug_spmu_regs`.
  - These arrays map enum-style register indices from userspace/debug tooling to the corresponding MMIO base addresses.
- `goya_coresight_timeout()`:
  - Common poll helper that waits for a bit to assert or deassert, with a longer timeout when `hdev->pldm` is enabled.
- Per-block configuration entry points:
  - `goya_config_stm()`
  - `goya_config_etf()`
  - `goya_config_etr()`
  - `goya_config_funnel()`
  - `goya_config_bmon()`
  - `goya_config_spmu()`
- Dispatcher API:
  - `goya_debug_coresight()` switches on `params->op` and invokes the matching configuration helper.
- Shutdown API:
  - `goya_halt_coresight()` walks all ETF instances plus the single ETR path and disables them during reset/teardown.
- Input structures are carried indirectly through `struct hl_debug_params` and its operation-specific payloads such as `struct hl_debug_params_stm`, `_etf`, `_etr`, `_bmon`, and `_spmu`.

## Control flow
- `goya_debug_coresight()` is the public entry point. It inspects `params->op`, routes to the corresponding block-specific helper, then performs a device read to flush posted MMIO writes.
- STM path:
  - `goya_config_stm()` validates the requested block index, unlocks the block, and either writes a full enable sequence from `hl_debug_params_stm` or clears masks/state and polls for disable completion.
  - It prefers `hdev->asic_prop.psoc_timestamp_frequency` when available, otherwise it falls back to the caller-provided frequency.
- ETF path:
  - `goya_config_etf()` validates the index, unlocks the block, skips no-op state transitions, issues flush/stop sequences, polls for completion, then configures sink mode and enable state.
- ETR path:
  - `goya_config_etr()` performs a similar flush/disable sequence, validates buffer address and size when enabling, configures AXI attributes when firmware security is off, and optionally returns the final write pointer when disabling.
  - `goya_etr_validate_address()` ensures the trace buffer lies inside the Goya DMMU virtual range and guards overflow of `addr + size`.
- Funnel path:
  - `goya_config_funnel()` only validates the index, unlocks the block, and writes either `0x33F` or `0`.
- BMON path:
  - `goya_config_bmon()` programs address match windows, capture configuration, and event routing IDs when enabled; otherwise it resets the monitor to broad default masks.
  - It contains a PCIe monitor workaround that changes the routing base for non-PCIe monitors.
- SPMU path:
  - `goya_config_spmu()` validates the number of event types or output slots, writes selected counters when enabling, and on disable snapshots event counters, overflow bits, and the 64-bit cycle counter into the caller-provided output buffer.
- `goya_halt_coresight()` is intentionally narrow: it disables all ETF instances first and then disables ETR, logging failures but continuing through the list.

## Dependencies
- Includes Goya CoreSight definitions, register and mask headers, and the private `goyaP.h` header for shared types and timeout constants.
- Relies on generic driver facilities:
  - `struct hl_device`, `struct hl_ctx`, `struct hl_debug_params`
  - `hl_poll_timeout()`
  - MMIO helpers/macros `WREG32`, `RREG32`
  - `hl_mem_area_inside_range()` for ETR buffer validation.
- Uses Linux-style error propagation and device logging via `dev_err()`.

## Integration points
- Exported through `goyaP.h` and later assigned into the ASIC ops table as `.debug_coresight` and `.halt_coresight`.
- Consumes `hdev->asic_prop.psoc_timestamp_frequency`, which is populated elsewhere during late initialization, so timestamp accuracy depends on the main initialization path.
- Accepts caller-owned input and output buffers through `struct hl_debug_params`; this is the main integration surface with higher-level debugfs/ioctl code in the shared driver.
- During reset, `goya_halt_engines()` in `goya.c` can use the registered `.halt_coresight` hook to quiesce trace infrastructure.

## Risks
- This file programs debug hardware by raw offsets and magic values. Any mismatch between register definitions and silicon revisions can break tracing or wedge debug blocks.
- Several operations are stateful and use polling for completion; timeout failures leave blocks in ambiguous intermediate states.
- `goya_config_etr()` trusts the DMMU address-range check but otherwise accepts caller-selected virtual buffer addresses and sizes, so its correctness depends on the surrounding MMU programming.
- `goya_config_spmu()` assumes the caller-provided output buffer is correctly sized and 64-bit aligned enough for `u64` results.
- The dispatcher treats timestamp configuration as deprecated and silently does nothing for that opcode, which is easy to overlook during feature work.

## Test/build signals
- Runtime validation is extensive:
  - Index bounds are checked against each lookup table.
  - Enable paths reject missing input payloads.
  - ETR and SPMU reject invalid sizes and counts.
- Poll-based completion checks in `goya_coresight_timeout()` provide concrete failure signals for ETF/ETR/STM transitions.
- There are no self-tests or standalone build hooks in this file; practical validation requires debug tooling that issues `HL_DEBUG_OP_*` requests against real hardware.
- Successful builds depend on the Goya-specific CoreSight register definitions and the shared debug parameter structures remaining in sync.
