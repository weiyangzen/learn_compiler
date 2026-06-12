# Research: sources/linux/drivers/accel/habanalabs/gaudi/gaudi_coresight.c

## Purpose

This file implements Gaudi-specific coresight debug control for the HabanaLabs driver. It translates generic `hl_debug_params` requests into direct MMIO programming sequences for trace sources and sinks, including STM blocks, ETFs, the PSOC ETR, funnels, bandwidth monitors, and SPMU performance counters. It also provides the shutdown path that halts active trace sinks during teardown or reset.

## Important APIs/Data Structures

- Static register-base tables `debug_stm_regs`, `debug_etf_regs`, `debug_funnel_regs`, `debug_bmon_regs`, and `debug_spmu_regs` map enum-style register indices from user/debug requests onto concrete Gaudi register blocks.
- `gaudi_coresight_timeout()` wraps `hl_poll_timeout()` and normalizes register-bit wait failures into `-EFAULT` plus a diagnostic message.
- `gaudi_config_stm()`, `gaudi_config_etf()`, `gaudi_config_etr()`, `gaudi_config_funnel()`, `gaudi_config_bmon()`, and `gaudi_config_spmu()` each own one debug block type and interpret `params->enable`, `params->input`, and optional `params->output`.
- `gaudi_etr_validate_address()` is the main safety gate for ETR capture buffers. It validates 50-bit addressing, overflow, and whether the requested range falls inside host PMMU memory, device DRAM, or SRAM.
- `gaudi_debug_coresight()` is the exported dispatcher used by the generic driver to route a debug opcode to the correct Gaudi configurator and flush the write posting path with a final `RREG32(mmHW_STATE)`.
- `gaudi_halt_coresight()` is the exported teardown helper that iterates over all ETF blocks and then disables the global ETR sink.

## Control Flow

- The common pattern for configurable sinks/sources is: validate `reg_idx`, derive `base_reg` from the static table, unlock the block with a lock-access register write, then either program enable registers from the typed input payload or clear/reset the block on disable.
- `gaudi_config_stm()` enables STM trace generation by programming hardware-event masks, stimulus-port masks, IDs, timestamps, and a DMA-channel-specific workaround. On disable it zeroes the relevant routing/state registers, waits for bit 23 in the control register to drop, and then reasserts the disabled state.
- `gaudi_config_etf()` first checks whether the ETF is already in the requested state. For state changes it requests formatter flush/stop through `FFCR`, waits for hardware acknowledgement using `gaudi_coresight_timeout()`, clears control, and either programs watermark/sink mode/formatter settings or zeroes them out.
- `gaudi_config_etr()` follows a similar stop-and-wait sequence, then validates the requested trace buffer. Enable flow rejects zero-sized buffers and invalid address ranges, derives the high address bits for `mmPSOC_GLOBAL_CONF_TRACE_ADDR`, adjusts AXI protection/burst policy when firmware security is disabled, and starts capture. Disable flow resets configuration and, if the caller supplied output space, reconstructs the 50-bit end-of-write pointer from `RWP`, `RWPHI`, and the global MSB register.
- `gaudi_config_bmon()` uses the input payload to install two address/mask windows plus bandwidth window/capture and trigger IDs, then enables measurement. Disable restores permissive defaults and disables capture.
- `gaudi_config_spmu()` has asymmetric enable/disable semantics. Enable validates the number of event selectors, writes them into the SPMU event-selector window, and starts counters. Disable requires an output buffer, reads back event counters, overflow state, and the 64-bit cycle count, then clears overflow.
- `gaudi_debug_coresight()` is a pure switch dispatcher over `params->op`; unsupported operations log and return `-EINVAL`, while the deprecated timestamp opcode intentionally does nothing.
- `gaudi_halt_coresight()` performs best-effort teardown: it loops through every ETF index, logging per-instance failures, then disables ETR once.

## Dependencies

- Includes `gaudiP.h` for `CORESIGHT_TIMEOUT_USEC`, `struct gaudi_device`, and the exported function declarations.
- Includes Gaudi-specific debug opcode/register-index definitions from `gaudi_coresight.h`.
- Depends on generated register addresses and field masks from `gaudi_regs.h`, `gaudi_masks.h`, and `gaudi_reg_map.h`.
- Uses generic HabanaLabs/MMIO infrastructure and helper macros such as `WREG32`, `RREG32`, `hl_poll_timeout`, `hl_mem_area_inside_range`, `FIELD_PREP`, `lower_32_bits`, and `upper_32_bits`.
- Consumes `hdev->asic_prop` address-range/security properties and `hdev->asic_specific` cast to `struct gaudi_device` for capability gating in ETR validation.

## Integration Points

- The generic driver enters through `gaudi_debug_coresight()` when servicing debug or ioctl-driven coresight operations described by `struct hl_debug_params`.
- ETR buffer validation integrates with the device memory model: PMMU host ranges are accepted only when `HW_CAP_MMU` is initialized, while SRAM/DRAM ranges rely on the fixed properties in `asic_prop`.
- Firmware security configuration changes the programmed ETR AXI attributes, so this file participates in the broader trusted/untrusted debug access policy.
- Reset/teardown flows call `gaudi_halt_coresight()` to stop trace sinks cleanly before broader device shutdown work continues.
- The final `RREG32(mmHW_STATE)` read in the dispatcher is an integration detail with the MMIO layer, ensuring prior writes reach the device before the ioctl/debug operation returns.

## Risks

- The implementation is register-programming heavy and uses literal offsets throughout each block sequence. Any drift between these sequences and the hardware specification can cause silent trace loss, stuck trace blocks, or writes into the wrong debug sub-block.
- Timeout handling is narrow: failed waits abort the current operation, but partial programming may already have occurred. Recovery depends on later reset or halt paths being robust.
- `gaudi_config_etr()` trusts caller-provided output buffer sizing when reconstructing the write pointer and trusts the typed input payload layout for enablement. Bad caller contracts can yield `-EINVAL` or incomplete observability.
- ETR host-memory acceptance depends on `hw_cap_initialized & HW_CAP_MMU`. If the capability bitmap is stale, valid host buffers may be rejected or invalid assumptions about translation may be made.
- SPMU disable computes `events_num` from `output_size / 8 - 2`; callers that mis-size the output buffer can underflow semantic expectations even though minimum-length checks catch only the smallest cases.
- `gaudi_halt_coresight()` disables ETFs and ETR only. Active STM/funnel/BMON/SPMU state is not explicitly reset there, so broader reset code must tolerate leftover producer-side configuration.

## Test/Build Signals

- Compile-time signals come from the tight dependency graph: this file must match the opcode enums, typed debug payloads, register-base tables, and bit-mask definitions from the Gaudi include set.
- Runtime logging is a primary signal. Invalid register indices, bad input pointers, illegal ETR buffers, and timeout paths all emit `dev_err()` messages with block-specific context.
- Functional validation should exercise both enable and disable flows for each opcode, especially timeout-sensitive ETF/ETR transitions, ETR address validation across host/DRAM/SRAM regions, and SPMU readback formatting.
- Reset-path testing is important because `gaudi_halt_coresight()` is best-effort and logs errors without escalating them, which can hide latent trace-block shutdown problems unless explicitly checked.
