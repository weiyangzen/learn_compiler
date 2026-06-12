# Research: sources/linux/drivers/net/ethernet/3com/typhoon.h

## Purpose

This header defines the host-to-firmware ABI for the 3Com Typhoon 3XP NIC driver. It provides packed descriptor layouts, ring index structures, command and response formats, stats response format, firmware file headers, register offsets, interrupt bits, reset values, boot commands, and status codes consumed by `typhoon.c`.

## Important APIs/Data Structures

- `struct basic_ring` and `struct transmit_ring` describe host-side ring state and write-register selection.
- `struct typhoon_indexes` is the shared producer/consumer index block written by both host and NIC in little-endian format.
- `struct typhoon_interface` is the boot record that gives the 3XP firmware DMA addresses and sizes for all rings and helper buffers.
- TX-side descriptors include `struct tx_desc`, `struct tcpopt_desc`, and `struct ipsec_desc`, with flags for descriptor type, validity, checksum offload, TSO, VLAN insertion, and IPsec metadata.
- RX-side descriptors include `struct rx_desc` and `struct rx_free`, covering completed packet metadata and free-buffer cookies.
- Firmware command/response uses `struct cmd_desc`, `struct resp_desc`, `INIT_COMMAND_NO_RESPONSE()`, and `INIT_COMMAND_WITH_RESPONSE()`.
- `struct stats_resp` describes the multi-descriptor statistics response used to populate `net_device_stats`.
- `struct typhoon_file_header` and `struct typhoon_section_header` define the firmware image format expected by the loader.

## Control Flow

- `typhoon.c` initializes a `typhoon_interface` in coherent memory using the DMA addresses of all rings, then boots the 3XP with that boot record.
- Runtime commands are created with the command initialization macros, written to the command ring, and consumed by firmware; responses are read from the response ring using the shared indexes.
- TX packets are described as a packet descriptor, optional option descriptors, and one or more fragment descriptors.
- RX buffers are donated through `rx_free` descriptors; firmware returns received packets through RX descriptors whose `addr` field is the host cookie from the free-buffer entry.
- Firmware download writes image-section metadata and DMA addresses through the register offsets and boot command constants in this header.

## Dependencies

- Kernel integer, endian, and packing types such as `u8`, `u16`, `u32`, `u64`, `__le16`, `__le32`, `__le64`, and `__packed`.
- `typhoon.c` provides all runtime users; this header does not include independent functions.
- The binary firmware must match these descriptor, register, command, and status definitions.

## Integration Points

- The netdev driver uses command constants for MAC address setup, RX filter changes, stats reads, transceiver selection, VLAN type, offload tasks, wake events, sleep, halt, and version reads.
- Register constants map host MMIO/PIO offsets used for reset, interrupts, self-interrupt, boot records, firmware download, TX ready, command ready, heartbeat, and status.
- Offload constants connect Linux features such as checksum, TSO, VLAN, filtering, and WOL to firmware command parameters.
- Stats and media status response layouts feed ethtool, carrier state, and `net_device_stats`.

## Risks

- All shared structures are packed firmware ABI. Field reordering, padding changes, or endian mistakes would break hardware communication.
- Many constants are already stored as `cpu_to_le*()` expressions, so mixing raw CPU-order bit operations with these values can produce incorrect command parameters.
- The comments note that only 32-bit DMA addresses are effectively supported despite 64-bit fields; high-address assumptions are unsafe.
- Descriptor valid/type bits share fields, so incorrect flag masking can cause firmware to interpret a descriptor as the wrong type.
- IPsec structures and commands are defined even though the driver does not implement full IPsec offload, so their presence should not be read as active feature support.

## Test/Build Signals

- Build signal: packed structure definitions must compile cleanly when included by `typhoon.c`.
- Firmware ABI signal: successful sleep-image boot, runtime download, command response processing, and RX/TX ring movement imply the structures and constants match the firmware.
- Runtime signal: stats reads, link status responses, VLAN/checksum offloads, and WOL commands exercise separate groups of constants from this header.
