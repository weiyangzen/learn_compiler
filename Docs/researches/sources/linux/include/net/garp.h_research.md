# Research: sources/linux/include/net/garp.h

## Purpose
Defines Generic Attribute Registration Protocol state, packet formats, and applicant APIs used for bridge/VLAN-style attribute registration.

## Important APIs/Data Structures
Packet structs include `garp_pdu_hdr`, `garp_msg_hdr`, and `garp_attr_hdr`. State enums model applicant states, events, and actions. `struct garp_attr` stores registered attributes in an rb-tree. `struct garp_application`, `garp_applicant`, and `garp_port` bind GARP applications to devices with timers, queues, locks, and RCU-managed applicant arrays.

## Control Flow
Applications register themselves, initialize applicants on devices, then request joins or leaves for attributes. The applicant state machine consumes local requests, received join/leave events, and transmit events to queue PDUs and update rb-tree attributes.

## Dependencies
Uses Ethernet definitions, STP protocol integration, skb control blocks, timers, rb-trees, spinlocks, and RCU.

## Integration Points
Integrates with STP-style link-layer protocol handling and device lifecycle through applicant init/uninit. GVRP is identified as the currently enumerated GARP application.

## Risks
`garp_cb()` overlays `skb->cb`; callers must avoid conflicting control block users. Applicant state and queued PDU handling are protected by locks and RCU, so teardown must coordinate with timers and readers. Attribute length/type must match application expectations.

## Test/Build Signals
Build signals are GARP/GVRP users. Runtime signals include application registration, join/leave request propagation, correct PDU parsing/formatting, timer-driven transmission, and clean applicant teardown under RCU.
