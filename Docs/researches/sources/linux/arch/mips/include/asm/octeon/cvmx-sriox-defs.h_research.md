# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-sriox-defs.h

## Purpose
`cvmx-sriox-defs.h` is the main register-definition header for the Octeon SRIO block. It covers discovery/identity, maintenance ops, inbound and outbound messaging, bells, credits, tag control, interrupt reporting, and MAC/buffer state.

## Important APIs/data structures
- Address macros span the full SRIO CSR space for up to four blocks: status/feature (`STATUS_REG`, `IP_FEATURE`, `ASMBLY_*`), interrupt state (`INT_ENABLE`, `INT_REG`, `INT_INFO*`, `INT2_*`), maintenance (`MAINT_OP`, `MAINT_RD_DATA`), messaging (`IMSG_*`, `OMSG_*`), bells (`RX_BELL*`, `TX_BELL*`), priorities/credits (`PRIOX_IN_USE`, `TLP_CREDITS`, `TX_CTRL`, `TX_STATUS`), and address-window/type control (`ACC_CTRL`, `MEM_OP_CTRL`, `S2M_TYPEX`, `TAG_CTRL`).
- The unions are extensive; the most central are:
  - `cvmx_sriox_status_reg`, `cvmx_sriox_ip_feature`, and `cvmx_sriox_asmbly_*` for basic block presence and capabilities.
  - `cvmx_sriox_int_enable`, `cvmx_sriox_int_reg`, `cvmx_sriox_int_info0-3` for error/event signaling.
  - `cvmx_sriox_imsg_*` and `cvmx_sriox_omsg_*` for inbound/outbound message steering, QoS/group mapping, silos, retries, and match rules.
  - `cvmx_sriox_maint_op` / `maint_rd_data` for configuration-space style maintenance transactions.
  - `cvmx_sriox_tx_bell`, `tx_bell_info`, `rx_bell`, and `rx_bell_seq` for doorbell transport.
- Many unions include `cn63xx` or `cn63xxp1` variants, showing revision-sensitive layouts.

## Control flow
- The header itself contains no executable code; control flow is entirely in the consuming driver or platform layer.
- A typical runtime sequence is:
  1. Check `STATUS_REG` / `IP_FEATURE` to confirm block availability and capability bits.
  2. Program access control, message routing, tags, and credits.
  3. Enable selected interrupt causes in `INT_ENABLE` and possibly `INT2_ENABLE`.
  4. Use maintenance, bell, or message CSRs during runtime and inspect `INT_INFO*` when faults occur.
- Maintenance transactions are modeled as write-then-poll flows using `pending`, `fail`, and `valid` bits.

## Dependencies
- Requires `CVMX_ADD_IO_SEG()` and Octeon MMIO helpers in the includer context.
- Uses standard integer typedefs and endianness guards.

## Integration points
- Core SRIO drivers, error handlers, and board-support code use this header as the typed CSR surface.
- Inbound message routing integrates with Octeon work scheduling because the `IMSG_QOS_GRPX` registers map messages into QoS/group destinations.
- Outbound messaging, bell delivery, and memory operations integrate with PCIe/SLI-style address translation and DMA policy elsewhere in the platform.

## Risks
- This is a very large block with many revision-specific layouts; misidentifying the active chip revision can silently corrupt configuration.
- Maintenance and bell/message registers expose transport-facing state, so bad writes can affect external fabric behavior, not just local bookkeeping.
- Interrupt status includes many severe transport/error conditions; callers must have a clear clear/ack/recovery policy.
- Messaging threshold and silo controls are resource-management knobs; poor settings can starve or overflow message paths.

## Test/build signals
- Build-time value is mostly type-safe CSR overlays; runtime validation requires SRIO-capable hardware and a real driver path.
- No SRIO build or hardware exercise was run as part of this research task.
