# Research: sources/linux/drivers/net/ethernet/intel/igbvf/defines.h

## Purpose
This header defines hardware constants used by the `igbvf` virtual-function driver. It centralizes descriptor limits, receive/transmit status bits, device control/status bits, jumbo frame limits, error codes, SRRCTL fields, queue enable bits, DCA flags, and reset timeouts.

## Important APIs/Data Structures
There are no functions or structures. The important definitions include descriptor alignment requirements (`REQ_TX_DESCRIPTOR_MULTIPLE`, `REQ_RX_DESCRIPTOR_MULTIPLE`), Rx status/error masks such as `E1000_RXD_STAT_DD`, `E1000_RXD_STAT_EOP`, and `E1000_RXDEXT_ERR_FRAME_ERR_MASK`, link status and speed bits in `E1000_STATUS_*`, transmit descriptor command/status bits, frame size limits, driver error values, SRRCTL descriptor and buffer-size fields, queue-enable bits, and `E1000_VF_INIT_TIMEOUT`.

## Control Flow
This file has no executable control flow. Its constants influence branches in other files: Rx cleanup checks descriptor done/end/error bits, link reporting decodes speed and duplex from `STATUS`, reset waits use `E1000_VF_INIT_TIMEOUT`, and Rx configuration uses SRRCTL size and descriptor type fields.

## Dependencies
It is included by `vf.h`, which then becomes the central include for `igbvf.h`, `vf.c`, `mbx.h`, and `netdev.c`. It relies on generic kernel helpers such as `BIT` and `GENMASK` being available through the includer environment.

## Integration Points
`netdev.c` uses these definitions for ring sizing, Rx checksum/error handling, Tx descriptor command setup, queue enable/disable, jumbo MTU bounds, and DCA relaxed-ordering control. `vf.c` uses status and reset constants to decode link and assert function-level reset. `ethtool.c` uses descriptor alignment and status constants when reporting or changing driver settings.

## Risks
These constants map directly to hardware register layouts. Incorrect values can cause descriptor misinterpretation, invalid queue programming, bad link reporting, missed checksum errors, or broken VF reset. Because the VF cannot directly control all PF-owned resources, errors in mailbox or status constants can look like PF communication failures rather than obvious local bugs.

## Test/Build Signals
Build failures are likely if constants are renamed or removed. Runtime signals include correct Rx/Tx descriptor processing, ethtool ring resizing alignment, link speed/duplex reporting, jumbo MTU behavior, and successful VF reset completion after PF reset events.
