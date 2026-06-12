# Research: sources/linux/drivers/infiniband/hw/hfi1/chip.h

## Purpose

This header is the central HFI1 chip contract for the rest of the driver. It collects chip-specific sizes, register-derived constants, packet buffer control fields, interrupt source ranges, link/firmware state values, counter indexes, CSR access helpers, and cross-file declarations implemented by `chip.c`, `firmware.c`, interrupt code, and receive/transmit paths.

## Important APIs/Data Structures

- Hardware sizing constants describe receive contexts, send contexts, SDMA engines, virtual lanes, PIO memory, eager buffers, expected receive entries, TID flows, and PKey table capacity.
- Packet and credit bitfields include `PBC_*` flags and masks, credit-return fields, receive-buffer limits, `RCV_INCREMENT`, `HDRQ_INCREMENT`, and CRC/link constants.
- Link and firmware constants model DCC logical link states, DC8051 physical states, host commands, host requests, idle messages, firmware configuration field IDs, CRC modes, loopback modes, and link-down reasons.
- CSR helpers expose `read_csr()`, `write_csr()`, `read_kctxt_csr()`, `write_kctxt_csr()`, `read_uctxt_csr()`, `write_uctxt_csr()`, `get_csr_addr()`, and per-chip capability probes such as `chip_rcv_contexts()`.
- Resource-lock interfaces include `acquire_chip_resource()`, `release_chip_resource()`, `check_chip_resource()`, `init_chip_resources()`, and constants such as `CR_SBUS`, `CR_EPROM`, `CR_I2C1`, and `CR_I2C2`.
- Counter enumerations define stable per-device and per-port indexes ending with `DEV_CNTR_LAST` and `PORT_CNTR_LAST`.
- `struct is_table` describes interrupt source ranges, their name formatter, and their interrupt handler callback.

## Control Flow

The file has no runtime body beyond inline helpers. Its control role is declarative: users include it to compute register offsets, encode fields, classify link and interrupt states, lock shared chip resources, and call implementations in other HFI1 source files. Inline CSR helpers add per-context spacing before delegating to `read_csr()` or `write_csr()`.

## Dependencies

- Includes `chip_registers.h` for the actual CSR base addresses, register offsets, shifts, and masks.
- Depends on HFI1 core types such as `struct hfi1_devdata`, `struct hfi1_pportdata`, `struct hfi1_ctxtdata`, and `struct send_context`, which are declared elsewhere in the driver.
- Uses Linux bit helpers and kernel integer types through transitive driver headers.

## Integration Points

- Receive and send paths use the size constants, PBC fields, receive header configuration helpers, counter indexes, and interrupt function declarations.
- Firmware and link-management code use the DC8051, LCB, SBus, CRC, host command, and physical/logical state constants.
- Debugfs and sysfs counter readers rely on `read_dev_cntr()`, `read_port_cntr()`, `hfi1_read_cntrs()`, and the counter enum ordering.
- EPROM, QSFP, I2C, SBus, and thermal paths integrate through chip resource flags in `ASIC_CFG_SCRATCH`.

## Risks

- Constants must match hardware documentation. A wrong mask, shift, context stride, or enum index can silently corrupt register programming or expose misleading counter data.
- The counter enum order is an ABI-like internal contract with counter name tables and debugfs/sysfs readers.
- Resource bits coordinate access between HFIs and possibly another OS, so incorrect acquisition or release can race firmware, EPROM, or I2C access.
- Inline CSR helpers assume fixed per-context spacing; using kernel-context helpers for user-context CSRs or vice versa targets the wrong register block.

## Test/Build Signals

- Compile coverage comes from most of the HFI1 driver because this header is widely included.
- Runtime signals include successful chip initialization, link bring-up, interrupt remapping, debugfs counter reads, EPROM/QSFP access, and absence of CSR parity or bad-address errors.
- Counter or link-state regressions commonly surface through debugfs counter files, port state transitions, or hardware error logs rather than through this header directly.
