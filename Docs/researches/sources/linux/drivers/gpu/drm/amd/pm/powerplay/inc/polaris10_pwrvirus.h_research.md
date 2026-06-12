# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/polaris10_pwrvirus.h

## Purpose

`polaris10_pwrvirus.h` embeds Polaris10 power-virus setup data as static register-write and DFY memory sections. It provides pre-configuration commands, multiple data payload sections, and post-configuration commands that a caller can replay to program compute queues and microcode/data buffers for a stress workload path.

## Important APIs/data structures

- `struct PWR_Command_Table` pairs a 32-bit `data` value with a register identifier in `reg`.
- `struct PWR_DFY_Section` describes a data payload with `dfy_cntl`, high/low destination address fields, `dfy_size`, and flexible `dfy_data[]`.
- `pwr_virus_table_pre[]` is a static command list that disables or configures RLC/CP/MEC/TCC/TCP state, loads MEC1 and MEC2 microcode data through `mmCP_HYP_MEC*_UCODE_*`, and ends with a `{0, 0xFFFFFFFF}` sentinel.
- `pwr_virus_section1` through `pwr_virus_section6` are static DFY payloads targeted at addresses such as `0x540fe800`, `0x540fef00`, `0x540ff000`, `0x54106500`, `0x54106900`, and `0x54116f00`.
- `pwr_virus_table_post[]` configures MEC/HQD/MQD queue state across repeated `mmSRBM_GFX_CNTL`, `mmCP_MQD_*`, `mmCP_HQD_*`, and `mmCP_PQ_WPTR_POLL_CNTL1` writes, then ends with the same sentinel pattern.
- The header locally defines `mmCP_HYP_MEC1_UCODE_ADDR`, `mmCP_HYP_MEC1_UCODE_DATA`, `mmCP_HYP_MEC2_UCODE_ADDR`, and `mmCP_HYP_MEC2_UCODE_DATA`.

## Control flow

There is no function body in this header. The intended execution order is data-driven: iterate `pwr_virus_table_pre` until the sentinel, write each `data` value to `reg`, transfer each `PWR_DFY_Section` using its control/address/size metadata, then iterate `pwr_virus_table_post` until its sentinel to activate queue state. The repeated HQD programming sequence suggests a caller selects MEC/pipe/queue instances with `mmSRBM_GFX_CNTL`, clears queue pointers, and activates queues.

## Dependencies

The command tables depend on register-name macros such as `mmRLC_CNTL`, `mmCP_ME_CNTL`, `mmCP_MEC_CNTL`, `mmTCC_CTRL`, `mmTCP_ADDR_CONFIG`, `mmCP_HQD_ACTIVE`, and many others. Those names are not defined in this file and must be provided by the including Polaris register header context. The structures require fixed-width integer types from the surrounding kernel include environment.

## Integration points

This file integrates with Polaris10-specific PowerPlay or diagnostic code that knows how to write GPU registers and transfer DFY sections into GPU-visible memory. It is not a generic API; the static payload addresses and register sequences are tied to the Polaris10 CP/MEC/HQD layout and are likely consumed by a specialized power-virus or stress-test programming routine.

## Risks

The data is opaque and hardware-specific, so accidental edits to constants, sizes, ordering, or sentinels can create hangs or unsafe hardware behavior. `PWR_DFY_Section` uses a flexible array in a statically initialized object and records `.dfy_size` separately from the initializer length; consumers must define whether size is in dwords or bytes and validate against actual payload length. The header assumes all required `mm*` register macros are already visible, so include ordering matters. Because the payload configures compute queues and low-level CP/MEC state, replaying it on the wrong ASIC or wrong firmware context is high risk.

## Test/build signals

Build coverage requires compiling a Polaris10 consumer with the correct register headers included before or alongside this file. Runtime validation signals are successful completion of the pre-table replay, section transfers, post-table replay, and later recovery to normal CP/MEC state without GPU reset. Static checks should verify both command arrays contain the `{0, 0xFFFFFFFF}` sentinel and each DFY section's recorded size matches the transfer logic used by its consumer.
