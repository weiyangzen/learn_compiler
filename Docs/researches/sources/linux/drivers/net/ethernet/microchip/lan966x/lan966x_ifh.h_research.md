# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_ifh.h

## Purpose
This header defines the LAN966x Injection Frame Header layout used for CPU injection and extraction.

## Important APIs/Data Structures
It defines `IFH_LEN`, `IFH_LEN_BYTES`, bit positions, and bit widths for timestamp, bypass, masquerade, length, rewriter command, PDU type, DSCP, source port, TCI, QoS class, CPU queue, destination ports, and other hardware metadata fields.

## Control Flow
The header is declarative. `lan966x_main.c` uses the positions and widths to pack outgoing IFHs and unpack extracted IFHs. FDMA and manual datapaths both depend on the same format constants.

## Dependencies
It has no external includes beyond its guard. Consumers rely on these constants matching LAN966x hardware bit ordering, where IFH is transmitted most-significant byte first.

## Integration Points
TX paths set bypass, destination port mask, QoS, VID, PTP rewrite command, PDU type, and timestamp ID. RX paths read source port, frame length, and timestamp. FDMA XDP transmit also writes minimal bypass/destination IFHs.

## Risks
Incorrect positions or widths corrupt CPU datapath metadata and can misdirect packets, break PTP timestamps, or produce invalid frame lengths. Some fields are documented as extraction-only and should be cleared on injection.

## Test/Build Signals
Build validation is compile-time use by IFH helpers. Runtime signals include correct source-port attribution on RX, correct destination port on CPU-injected TX, valid PTP timestamps, and successful FDMA/manual datapath interoperability.
