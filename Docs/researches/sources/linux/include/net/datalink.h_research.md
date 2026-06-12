# Research: sources/linux/include/net/datalink.h

## Purpose
`datalink.h` defines the lightweight datalink protocol registration object used by INET datalink/LLC integration.

## Important APIs/data structures
The only main data structure is `struct datalink_proto`, containing an 8-byte type field, LLC SAP pointer, header length, receive callback, request callback, and list node.

## Control flow
Protocol instances are linked into a list, receive sk_buffs through `rcvfunc`, and can generate datalink requests through `request` using a destination hardware address.

## Dependencies
It depends on list handling and forward declarations for LLC SAP, net devices, packet types, and sk_buffs.

## Integration points
The structure connects LLC SAP handling with network device receive paths and protocol-specific datalink header generation.

## Risks
This is a small contract header; risks are callback signature mismatch, stale list membership, and incorrect `header_length` causing packet headroom errors.

## Test/build signals
Build coverage comes from datalink/LLC users. Runtime signals would be successful packet receive and request generation through registered datalink protocols.
