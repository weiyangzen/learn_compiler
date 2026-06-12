# Research: sources/linux/net/core/ptp_classifier.c

## Purpose
`ptp_classifier.c` provides a classic BPF-based classifier for Precision Time Protocol packets and helpers to parse and identify PTP headers after classification.

## Important APIs/Data Structures
- `static struct bpf_prog *ptp_insns` holds the compiled classifier program.
- `ptp_classify_raw()` runs the BPF program on an SKB and returns PTP class bits.
- `ptp_parse_header()` computes the PTP header pointer for VLAN, IPv4/UDP, IPv6/UDP, or L2 PTP packets.
- `ptp_msg_is_sync()` parses the header and checks whether the PTP message type is SYNC.
- `ptp_classifier_init()` compiles the static `sock_filter` instruction array at boot.
- Class bits include `PTP_CLASS_IPV4`, `PTP_CLASS_IPV6`, `PTP_CLASS_L2`, `PTP_CLASS_VLAN`, `PTP_CLASS_VMASK`, and `PTP_CLASS_PMASK`.

## Control Flow
The BPF program first reads the Ethernet type and branches through IPv4, IPv6, 802.1Q, and raw IEEE 1588 paths. IPv4 paths require UDP and reject fragments. UDP paths require destination port `PTP_EV_PORT` (319). L2 paths reject general-message types when there is no port context. Matching paths mask the PTP version/message nibble and OR in transport/class flags; nonmatching paths return `PTP_CLASS_NONE`.

After classification, `ptp_parse_header()` starts at the MAC header, skips one VLAN header when indicated, skips Ethernet, and then skips IPv4 plus UDP, IPv6 plus UDP, or no network header for L2. It verifies that a full `struct ptp_header` lies inside the linear SKB data before returning a pointer. `ptp_msg_is_sync()` delegates to `ptp_get_msgtype()`.

## Dependencies
The file depends on SKB header layout, classic BPF filter creation and execution, PTP classification constants, VLAN/IPv4/IPv6/UDP header lengths, and `struct ptp_header` definitions from `<linux/ptp_classify.h>`.

## Integration Points
NIC timestamping and PTP-aware networking paths can call `ptp_classify_raw()` to decide whether an SKB carries timestamp-relevant PTP traffic, then use `ptp_parse_header()` or `ptp_msg_is_sync()` for protocol-specific decisions. `ptp_classifier_init()` must run during initialization before classifiers are used.

## Risks
The BPF program assumes fixed header locations and only handles one 802.1Q tag. IPv6 extension headers are not parsed; the program checks the next-header byte directly. `ptp_parse_header()` checks bounds against `skb->data + skb->len` but still assumes the needed bytes are linear. Divergence between the assembly comment and the filter array would be hard to spot without tests.

## Test/Build Signals
Build signals include exported GPL symbols for classifier and parsing helpers. Runtime signals include successful `BUG_ON(bpf_prog_create(...))` initialization, expected class values for IPv4/IPv6/VLAN/L2 PTP event packets, `PTP_CLASS_NONE` for fragments or wrong UDP ports, and false return from `ptp_msg_is_sync()` when the header is absent or not a SYNC message.
