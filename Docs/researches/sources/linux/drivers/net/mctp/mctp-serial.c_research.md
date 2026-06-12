# Research: sources/linux/drivers/net/mctp/mctp-serial.c

## Purpose
Implements the DSP0253 MCTP serial transport as tty line discipline `N_MCTP`. Opening the line discipline creates an MCTP netdev backed by the tty.

## Important APIs/Data Structures
`struct mctp_serial` stores the tty, netdev, IDA index, RX/TX state machines, CRC state, work item, and fixed buffers. `enum mctp_serial_state` drives framing. Important callbacks are `tty_ldisc_ops.open/close/receive_buf/write_wakeup`, `ndo_start_xmit`, and `ndo_uninit`.

## Control Flow
Opening the line discipline requires `CAP_NET_ADMIN`, allocates `mctpserial%d`, registers it with `MCTP_PHYS_BINDING_SERIAL`, and installs private tty data. TX copies one MCTP packet into `txbuf`, stops the netdev queue, schedules work, emits frame marker/version/length/data/FCS/trailing marker, and resumes the queue when complete. RX consumes tty bytes, parses frame/header/data/escape/trailer states, validates CRC-CCITT, and injects a zero-hardware-address skb into MCTP.

## Dependencies
Depends on tty line discipline registration, MCTP core, netdevice APIs, workqueues, CRC-CCITT, IDA allocation, and standard MCTP UAPI line discipline numbering.

## Integration Points
Users select this transport by setting `N_MCTP` on a tty. It integrates with MCTP routing via a no-link-address netdev and fixed MTU equal to the serial baseline payload plus MCTP header.

## Risks
RX and TX share a spinlock and fixed-size buffers; state-machine errors can drop synchronization until a frame marker. Partial tty writes, escaped frame bytes, queue-stop correctness, and close while work is pending are the main failure points.

## Test/Build Signals
The file includes KUnit coverage under `CONFIG_MCTP_SERIAL_TEST` for `next_chunk_len` escape chunking. Runtime signals include successful line discipline registration, netdev creation on `ldattach`/equivalent setup, frame CRC drops on corrupted input, and no pending work after close.
