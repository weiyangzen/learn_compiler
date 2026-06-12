# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_if.h

## Purpose

`ionic_if.h` is the firmware/hardware ABI contract for the Pensando/AMD Ionic Ethernet driver. It defines command opcodes, completion status values, queue descriptors, device/LIF/port identity layouts, register blocks, event formats, statistics blocks, and feature bits shared by the driver and device firmware.

## Important APIs/Data Structures

- `enum ionic_cmd_opcode` enumerates device, port, LIF, queue, VF, RDMA, CMB, QoS, and firmware command opcodes used by device-command registers and AdminQ.
- `enum ionic_status_code` defines firmware completion statuses that driver code maps to Linux errno values.
- `struct ionic_admin_cmd` and `struct ionic_admin_comp` are the generic AdminQ descriptor and completion envelopes; `color_match()` interprets CQ color bits.
- Device identity structures include `union ionic_drv_identity`, `union ionic_dev_identity`, and final `struct ionic_identity`.
- LIF-facing structures include `union ionic_lif_identity`, `union ionic_lif_config`, `struct ionic_lif_info`, `struct ionic_lif_status`, and `struct ionic_lif_stats`.
- Queue ABI structures include `struct ionic_q_identify_cmd`, `union ionic_q_identity`, `struct ionic_q_init_cmd`, `struct ionic_q_init_comp`, `struct ionic_q_control_cmd`, and `enum ionic_q_control_oper`.
- Data-path descriptors include `struct ionic_txq_desc`, TX SG variants, `struct ionic_txq_comp`, `struct ionic_rxq_desc`, RX SG descriptors, and `struct ionic_rxq_comp`.
- Port, VF, RX filter, RSS, timestamp, CMB, QoS, firmware download/control, and RDMA command structures are all declared here so command builders can share exact byte layouts.
- MMIO register layouts include `union ionic_dev_info_regs`, `union ionic_dev_cmd_regs`, `union ionic_dev_regs`, `struct ionic_hwstamp_regs`, `struct ionic_doorbell`, and BAR offset/size constants.

## Control Flow

This header does not execute control flow directly. It enables runtime flow by defining the exact messages consumed by `ionic_main.c` device-command helpers and `ionic_lif.c` AdminQ paths: identify/init/reset commands populate identity/config data, queue init/control descriptors create and enable rings, notify events drive link/reset handling, and timestamp register layouts feed PHC reads.

## Dependencies

The header depends on Linux integer/endian types and bit helpers available to driver sources that include it. Its fields are intentionally little-endian (`__le16`, `__le32`, `__le64`) where the device owns representation, and consumers must use endian conversion helpers before interpreting values.

## Integration Points

- `ionic_main.c` uses command/status opcodes, `struct ionic_identity`, and dev command completion structures for setup, identify, reset, and port control.
- `ionic_lif.c` uses LIF identity/config, queue identity/init/control commands, RX filter commands, RX mode flags, RSS attributes, VF attributes, and queue descriptor layouts.
- `ionic_phc.c` uses timestamp feature bits, packet class masks, `IONIC_CMD_LIF_SETPHC`, and hardware timestamp registers.
- `ionic_regs.h` complements this header by providing inline MMIO accessors for interrupt and doorbell register blocks.

## Risks

- This is an ABI header: field order, size, alignment, and endian annotations must remain compatible with firmware.
- Descriptor bit masks and command opcodes are shared contracts; changing values can silently break device communication.
- Several unions overlay command-specific payloads on fixed-size register/AdminQ buffers, so callers must zero unused fields and copy only bounded sizes.
- Feature negotiation is mandatory because newer definitions such as CMB rings, timestamping, RSS, or queue descriptor variants may not exist on older firmware.

## Test/Build Signals

- Compile coverage should catch type/layout references from all Ionic driver objects.
- Runtime probe signals include successful device identify, LIF identify, queue identify, and AdminQ completions using these structures.
- Error logs from status mapping, unsupported opcodes, queue init failures, or malformed firmware strings often indicate ABI or endian mismatches.
- Data path validation should include TX/RX descriptor completion, RSS, VLAN filtering, timestamp packet steering, VF attributes, CMB allocation, and firmware reset recovery paths.
