# Research: sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c

## Purpose
`gaudi2_coresight.c` implements the Gaudi2-specific coresight debug programming path. It translates generic debug requests into register writes for STM, ETF, ETR, funnel, bus monitor, and SPMU blocks, and it prunes those tables at init time to hide fused-off or disabled hardware units.

## Important APIs/data structures
- Large static tables `debug_stm_regs`, `debug_etf_regs`, `debug_funnel_regs`, `debug_bmon_regs`, and `debug_spmu_regs` map logical coresight component IDs to MMIO base addresses. Zero-valued entries mean “ignore this component”.
- `struct component_config_offsets` groups the funnel/ETF/STM/SPMU/BMON IDs that belong to one logical engine. Binning tables such as `tpc_binning_cfg_table`, `decoder_binning_cfg_table`, `hmmu_binning_cfg_table`, `hbm_mc0_binning_cfg_table`, `hbm_mc1_binning_cfg_table`, `edma_binning_cfg_table`, and `xbar_edge_binning_cfg_table` drive feature-masking.
- Core helper routines:
  - `gaudi2_coresight_timeout()` wraps `hl_poll_timeout()` with PLDM-aware timeout scaling.
  - `gaudi2_unlock_coresight_unit()` writes the lock-access register and waits for unlock completion.
  - `gaudi2_config_stm()`, `gaudi2_config_etf()`, `gaudi2_config_etr()`, `gaudi2_config_funnel()`, `gaudi2_config_bmon()`, `gaudi2_config_spmu()` implement per-component programming.
  - `gaudi2_debug_coresight()` is the public dispatcher called with `struct hl_debug_params`.
  - `gaudi2_halt_coresight()` disables trace sinks during shutdown/reset.
  - `gaudi2_coresight_init()` and `gaudi2_coresight_set_disabled_components()` mask out unavailable units by zeroing table entries.

## Control flow
- Initialization path:
  1. `gaudi2_coresight_init()` reads enabled masks from `hdev->asic_prop`.
  2. For each unit class, it calls `gaudi2_coresight_set_disabled_components()`.
  3. That helper computes `disabled_mask = ~enabled_mask & full_mask` and zeros the matching entries in the global register tables for every disabled component and associated subcomponent.
- Runtime debug path:
  1. `gaudi2_debug_coresight()` switches on `params->op`.
  2. The selected configurator validates `params->reg_idx`, resolves a base address from the relevant table, and returns success immediately if the base is `0`.
  3. On PLDM systems, most configurators probe a signature register first and skip stubbed blocks that read back `0`.
  4. STM/ETF/ETR/funnel paths unlock the coresight block before writing control registers.
  5. Enable and disable paths are asymmetric: enable programs caller-supplied configuration, while disable resets registers and sometimes returns collected state through `params->output`.
- Component specifics:
  - `gaudi2_config_stm()` loads host-event masks, stimulus port masks, IDs, timestamp frequency, and trace control, or clears them and waits for disable completion.
  - `gaudi2_config_etf()` flushes the formatter, waits for readiness, then programs sink mode, buffer watermark, and trace enable.
  - `gaudi2_config_etr()` validates the destination buffer against MMU/DRAM/SRAM windows, programs AXI attributes and buffer registers, and on disable can return the final write pointer.
  - `gaudi2_config_bmon()` resets the monitor, writes address filters, tracing IDs, bandwidth/window controls, and starts or clears the monitor.
  - `gaudi2_config_spmu()` programs up to six event counters, enables the cycle counter and event mask, and on disable can dump counters plus overflow and cycle-count values.
  - `gaudi2_halt_coresight()` disables all ETFs except on PLDM, then disables the global ETR.

## Dependencies
- Includes `gaudi2_coresight_regs.h` for standardized per-block register offsets and `uapi/drm/habanalabs_accel.h` for debug op and parameter definitions.
- Relies heavily on `gaudi2P.h` types and constants through the indirect include chain: enum IDs, `CORESIGHT_TIMEOUT_USEC`, hardware capability bits, and `struct gaudi2_device`.
- Uses generic habanalabs MMIO/polling helpers and macros such as `RREG32`, `WREG32`, `RMWREG32`, `hl_poll_timeout`, `hl_mem_area_inside_range`, `FIELD_PREP`, `GENMASK`, and Linux logging/error codes.

## Integration points
- Exposes the public Gaudi2 coresight entry points declared in `gaudi2P.h`: `gaudi2_coresight_init`, `gaudi2_debug_coresight`, and `gaudi2_halt_coresight`.
- Consumes generic user debug requests via `struct hl_debug_params` and its operation-specific payload structs (`hl_debug_params_stm`, `_etf`, `_etr`, `_bmon`, `_spmu`).
- Integrates with device topology through `hdev->asic_prop` enabled masks and with the Gaudi2 private device state via `struct gaudi2_device *gaudi2 = hdev->asic_specific`.
- ETR programming depends on `ctx->asid`, so trace capture is tied into the MMU/address-space model rather than being an isolated debug path.

## Risks
- The file depends on enormous static ID-to-base tables. A single enum/table mismatch can route writes to the wrong block with little local protection beyond bounds checks.
- Zero-base skipping is intentional for masked or stubbed hardware, but it can also hide accidental table corruption because failures degrade into no-ops.
- PLDM handling uses “read register equals zero” as a stub detector; if a valid device revision ever reports zero for those probes, tracing could be incorrectly skipped.
- ETR buffer validation is security-sensitive. Incorrect address-range assumptions or stale capability bits could allow invalid trace DMA programming.
- `gaudi2_coresight_set_disabled_components()` mutates global static tables in place, so later callers see a device-binned view. That simplifies runtime logic but increases coupling to initialization order and single-image assumptions.

## Test/build signals
- Runtime error reporting is detailed: each path emits `dev_err()` on invalid indices, bad parameters, timeout failures, or invalid ETR buffers.
- Timeouts and dummy reads suggest this code has been tuned against real hardware/PLDM behavior rather than only compile-time expectations.
- There are no explicit self-tests in this source; practical verification signals are successful polling, correct output-buffer capture on SPMU/ETR disable, and stable behavior during `gaudi2_halt_coresight()`.
- Build signals are mainly array-bounds coupling to enums imported from headers; if those diverge, compilation may still succeed, so runtime integration testing is important.
