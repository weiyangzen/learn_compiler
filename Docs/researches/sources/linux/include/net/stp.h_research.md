# Research: sources/linux/include/net/stp.h

## Purpose
Declares the small bridge Spanning Tree Protocol registration interface used to plug an STP implementation into networking code.

## Important APIs/data structures
`struct stp_proto` contains `rcv()` for receiving STP frames and `group_address` for the protocol multicast destination. The exported functions are `stp_proto_register()` and `stp_proto_unregister()`.

## Control flow
An STP provider registers a `struct stp_proto`; bridge or link-layer code can then dispatch received STP packets through the registered `rcv()` callback. Unregistration removes that callback contract.

## Dependencies
Depends on `struct sk_buff` and basic Ethernet address handling implied by the `group_address` pointer. The header itself is intentionally minimal.

## Integration points
Integrates with bridge/STP receive paths and protocol modules that provide STP processing for bridge ports.

## Risks
The receive callback must remain valid while registered, and the group address must match the expected STP multicast address. Because this header does not encode locking, users must follow the implementation-side registration lifetime rules.

## Test/build signals
Build coverage comes from bridge/STP modules. Runtime signals include successful STP frame reception, registration/unregistration during module load and unload, and bridge topology-state tests.
