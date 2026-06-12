# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_mbox.h

## Purpose
This header defines the VF-side PF/VF mailbox ABI and public mailbox helper APIs. It mirrors the PF opcode and word layout definitions so the VF can issue control commands to the PF and decode responses.

## Important APIs/Data Structures
The key data structure is `union octep_pfvf_mbox_word`, with generic, data-fragment, version, MAC, MTU, link state/status, firmware info, and offload views. Important constants include current protocol version, timeout wait count/delay, retry count, max six-byte payload, bulk buffer size, and fragment flag. Function prototypes expose setup/delete, command send, bulk read, and higher-level mailbox operations.

## Control Flow
The header describes the command protocol: VF sends a `CMD` word, PF replies with ACK or NACK in the same word layout, and larger payloads are obtained by an initial size request followed by fragment reads. Notifications from PF use command type without requiring a response.

## Dependencies
It depends on `struct octep_vf_device` being declared by `octep_vf_main.h` include ordering. It relies on Linux integer and bitfield behavior from including C files.

## Integration Points
The definitions must remain synchronized with PF `octep_pfvf_mbox.h`. `octep_vf_main.c` uses the wrapper prototypes for netdev operations and probe setup. `octep_vf_ethtool.c` indirectly relies on the bulk-read protocol for stats and link settings.

## Risks
Any mismatch with the PF header breaks mailbox interoperability. Packed bitfields in a 64-bit union are sensitive to compiler layout and endian assumptions. The VF header lacks a `s_get_mtu` view present in the PF header, so future GET_MTU use would need ABI cleanup. Buffer and payload limits must stay large enough for link/stat structures.

## Test/Build Signals
Compile-time signal is successful VF mailbox and main builds. Runtime validation is version negotiation, ACK/NACK interpretation, fragmented data reads, notification handling, and proper error codes on timeout, NACK, unsupported command, or missing mailbox.
