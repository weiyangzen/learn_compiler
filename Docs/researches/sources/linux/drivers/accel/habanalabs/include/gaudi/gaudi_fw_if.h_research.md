# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_fw_if.h

## Purpose
This header defines small but important host/firmware interface details for Gaudi: MSI index assignments for selected events, firmware image offsets, an HBM temperature adjustment constant, and compact data structures used in firmware-generated event payloads and cold-reset state exchange.

## Important APIs/data structures
Important constants:
- MSI routing: `GAUDI_EVENT_QUEUE_MSI_IDX`, `GAUDI_NIC_PORT1_MSI_IDX`, `GAUDI_NIC_PORT3_MSI_IDX`, `GAUDI_NIC_PORT5_MSI_IDX`, `GAUDI_NIC_PORT7_MSI_IDX`, `GAUDI_NIC_PORT9_MSI_IDX`.
- Firmware layout: `UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`.
- Thermal policy: `HBM_TEMP_ADJUST_COEFF`.
- PLL threshold: `GAUDI_PLL_FREQ_LOW`.

Important types:
- `enum gaudi_nic_axi_error`: enumerates NIC-side AXI fault causes such as `RXB`, `RXE`, `TXS`, `TXE`, `QPC_RESP`, `NON_AXI_ERR`, `TMR`.
- `struct eq_nic_sei_event`: compact 64-bit payload with `axi_error_cause`, `id`, and padding, intended to describe a NIC SEI interrupt cause.
- `struct gaudi_cold_rst_data`: 32-bit union with bitfield view and little-endian raw word; currently exposes `spsram_init_done`.

## Control flow
The file has no executable flow, but it participates in several firmware/driver exchanges:
1. Firmware images are placed using the fixed offsets.
2. MSI setup code routes selected firmware or NIC notifications to the predefined vectors.
3. When NIC SEI events arrive, consumers decode the payload using `eq_nic_sei_event` and the `gaudi_nic_axi_error` enum.
4. Cold-reset code reads or writes `gaudi_cold_rst_data` to detect whether SRAM initialization completed.

## Dependencies
Direct dependencies:
- Linux integer type definitions through the use of `__u8` and `__le32`.

Implicit dependencies:
- Firmware code that emits payloads and respects the same structure layout.
- Interrupt setup code aware of the fixed MSI assignments.
- Scratchpad or cold-reset register plumbing elsewhere in the driver.

## Integration points
- Firmware loading and boot management.
- NIC interrupt/event handling.
- Reset and boot-state handoff between PSOC/firmware and host driver.
- Thermal management through the HBM temperature adjustment coefficient.

## Risks
- These definitions are ABI-like. Changing struct layout, offsets, or MSI indices would break host/firmware coordination.
- The use of bitfields inside `gaudi_cold_rst_data` depends on surrounding code being careful about endianness and exact field semantics.
- The comments indicate semantic meaning but not versioning; compatibility across firmware revisions must be managed externally.

## Test/build signals
- Build-time signal is strong enough to catch type or include issues.
- Runtime validation requires firmware boot tests, NIC SEI event decoding tests, and reset-flow tests that observe `spsram_init_done`.
- The explicit comments on `eq_nic_sei_event` provide good intent documentation for payload decoding.

