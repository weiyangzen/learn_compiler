# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/txrx.h

## Purpose
`txrx.h` defines WCN36XX TX/RX descriptor layouts, descriptor constants, and the public TX/RX functions consumed by the rest of the driver.

## Important APIs and Data Structures
- Constants define 802.11 header length, BMU work queue ID, default TID, broadcast/unicast work queue IDs, and descriptor rate classes.
- `enum wcn36xx_txbd_ssn_type` selects how sequence numbers are filled for host, non-QoS DPU, and QoS DPU cases.
- `struct wcn36xx_pdu` is embedded in both RX and TX descriptors and carries header/data offsets, lengths, TID, sequence-number mode, and PDU indexing.
- `struct wcn36xx_rx_bd` describes firmware/DMA RX metadata including flags, channel/rate/PHY stats, reorder state, frame subtype, MSDU size, and A-MSDU segment flags.
- `struct wcn36xx_tx_bd` describes the TX metadata consumed by DXE/firmware: completion bits, encryption bypass, queue/rate/ack policy, STA index, DPU descriptor index, timing fields, and embedded PDU.
- Public functions are `wcn36xx_rx_skb()`, `wcn36xx_start_tx()`, and `wcn36xx_process_tx_rate()`.

## Control Flow
- RX descriptors precede received payloads in skbs and are parsed by `wcn36xx_rx_skb()`.
- TX descriptors are built by `wcn36xx_start_tx()` and passed with the skb to the DXE transmit path.
- The shared `wcn36xx_pdu` layout lets RX and TX logic reason about header offsets, payload offsets, and MPDU length consistently.

## Dependencies
- Includes Linux Ethernet helpers and `wcn36xx.h`.
- Uses mac80211 skb/status-related types, `struct ani_global_class_a_stats_info`, and driver-private `struct wcn36xx`/`struct wcn36xx_sta`.
- Descriptor bitfield ordering is compiler and target ABI sensitive, matching the hardware/firmware contract used by `txrx.c`.

## Integration Points
- `txrx.c` implements all declared functions and consumes the descriptor definitions.
- SMD stats handling calls `wcn36xx_process_tx_rate()` to translate firmware statistics into cfg80211 station info.
- DXE code receives `struct wcn36xx_tx_bd` from the TX path and provides skbs containing `struct wcn36xx_rx_bd` to the RX path.

## Risks
- Bitfield layout changes, compiler differences, or endianness mistakes can break descriptor interpretation.
- Many fields are only partially documented; changes require comparing against firmware expectations, not just C call sites.
- The header includes `wcn36xx.h`, while `wcn36xx.h` also includes `txrx.h`; include guards currently prevent recursion issues.

## Test and Build Signals
- Compile signals include bitfield syntax, missing firmware stats types, and circular include issues.
- Runtime signals are correct RX frame delivery, TX descriptor acceptance by firmware/DXE, correct TX status behavior, and plausible reported rates/statistics.
