# Research: sources/linux/drivers/nvmem/microchip-otpc.c

## Purpose
Exposes Microchip SAMA7G5 OTP controller packetized memory as a read-only NVMEM provider.

## Important APIs/data structures
`struct mchp_otpc` holds MMIO base, device, packet list, and count. `struct mchp_otpc_packet` maps logical packet IDs to hardware word offsets. `mchp_otpc_read()` reads packet headers and payload data through controller registers.

## Control flow
Probe maps MMIO and scans packets with `mchp_otpc_init_packets_list()`, which repeatedly prepares reads, reads header payload size, and records packet offsets until an empty packet or maximum size. NVMEM reads treat the external offset divided by stride as packet ID, then transfer header and payload words for requested length.

## Dependencies
Uses list management, bitfield helpers, poll timeouts, MMIO accessors, OF matching, and NVMEM registration.

## Integration points
Matches `microchip,sama7g5-otpc`; logical NVMEM offsets are packet IDs rather than linear OTP addresses, so consumers must know the packet layout.

## Risks
The hardware does not provide direct linear offset mapping; incorrect consumers can read unexpected packet starts. Packet scanning trusts header sizes until the 11 KiB cap. The payload loop decrements a size read from hardware and depends on packet format correctness.

## Test/build signals
Build creates the `mchp-otpc` driver. Runtime failures surface as read-poll timeout or `-EINVAL` for unknown packet IDs.
