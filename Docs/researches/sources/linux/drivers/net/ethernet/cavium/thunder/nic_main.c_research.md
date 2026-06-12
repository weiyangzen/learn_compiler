# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nic_main.c

## Purpose

This file implements the Cavium Thunder NIC physical-function PCI driver. It initializes PF hardware, maps BGX LMACs to VFs, enables SR-IOV, handles PF mailbox interrupts, and programs hardware on behalf of VF mailbox requests.

## Important APIs/Data Structures

- `struct hw_info` records per-SoC hardware capacities: BGX count, channels, CPI/RSSI counts, RSS table size, and scheduler levels.
- `struct nicpf` is PF private state: PCI device, hardware info, node, SR-IOV flags, VF enable state, register base, VF/SQS mapping, LMAC mapping, CPI/RSSI bases, PKIND config, and MSI-X IRQ state.
- `nic_reg_read()` and `nic_reg_write()` wrap relaxed 64-bit MMIO accesses.
- Mailbox helpers send READY/ACK/NACK, BGX stats, RSS size, NICVF pointer, and SQS allocation replies.
- `nic_probe()` and `nic_remove()` are the PCI driver lifecycle entry points.

## Control Flow

- Probe enables the PCI device, requests regions, sets a 48-bit DMA mask, maps PF registers, detects node and hardware capabilities, allocates LMAC mapping, initializes hardware, maps LMACs to primary VFs, registers mailbox interrupts, and enables SR-IOV with primary plus optional secondary qsets.
- Hardware initialization enables NIC, backpressure, timestamp timeouts, PKIND frame limits, Tx padding workaround, interrupt timer, VLAN ethertype handling, and CQM drop level.
- Mailbox interrupt handling reads the two-register VF message, dispatches by `mbx.msg.msg`, programs PF registers or BGX state, and returns ACK/NACK or a data response.
- VF configuration messages program qsets, receive queues, send queues, channel/CPI/RSS mappings, maximum frame size, loopback, stats reset, PFC, timestamping, multicast filters, and link-status replies.
- Remove disables SR-IOV if active, unregisters interrupts, releases regions, disables PCI, and clears driver data.

## Dependencies

- Uses Linux PCI, MSI-X, SR-IOV, module, interrupt, Ethernet, OF, and VLAN APIs.
- Depends on `nic.h`, `nic_reg.h`, `q_struct.h`, and `thunder_bgx.h` for mailbox structures, register offsets, queue constants, and BGX services.
- Uses ThunderX platform ordering assumptions to justify relaxed MMIO accessors.

## Integration Points

- VFs depend on this PF for initial identity, MAC address, link status, queue register programming, RSS indirection, stats, PFC, timestamping, and multicast mode.
- BGX functions connect logical VFs to physical LMACs and control MAC/link/filter behavior.
- Kbuild links this as `nicpf` when `CONFIG_THUNDER_NIC_PF` is enabled.
- SR-IOV exposes primary VFs and secondary qset VFs to the VF driver.

## Risks

- Mailbox handling trusts VF-provided queue numbers and message fields in many register writes; validation gaps can misprogram PF resources.
- Several paths are silicon-specific. Pass1 hardware changes mailbox write order and disables some ring settings; pass2 and 81xx/83xx use different channel/scheduler assumptions.
- `nic_reset_stat_counters()` builds one `reg_addr` and ORs RQ/SQ base bits in sequence; if both masks are set for one index, the SQ write can inherit the RQ base bit, which is worth auditing.
- SR-IOV sizing depends on LMAC count, total VF count, CPU count, and NUMA node count; mismatches can leave fewer queues than VF code expects.
- PF mailbox interrupt handling does substantial configuration work synchronously in interrupt context.

## Test/Build Signals

- Build signal: `CONFIG_THUNDER_NIC_PF` builds `nicpf` from this file and shared Thunder headers.
- Runtime signal: PF probe logs SR-IOV enablement, VFs receive READY responses, and VF queue configuration messages receive ACKs.
- Failure signal: SR-IOV enable failure, mailbox NACKs, receive-queue sync timeout, missing BGX MAC/link data, or VF link/configuration timeouts indicate PF setup or mailbox problems.
