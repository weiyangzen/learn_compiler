# Research: sources/linux/include/net/dropreason-core.h

## Purpose
`dropreason-core.h` defines the core `enum skb_drop_reason` values used by skb drop tracing and `kfree_skb_reason()` consumers.

## Important APIs/data structures
The header provides the `DEFINE_DROP_REASON` macro list, `enum skb_drop_reason`, subsystem mask/shift definitions, and helper macros `SKB_DR_INIT`, `SKB_DR`, `SKB_DR_SET`, and `SKB_DR_OR`.

## Control flow
Networking code initializes a drop reason, updates it when a specific drop condition is known, and passes the resulting enum to drop/free tracing paths. `SKB_DR_OR` preserves the first specific reason unless the current value is unspecified or not dropped yet.

## Dependencies
This header is largely standalone but its enum values are consumed by skb free/drop instrumentation, tracepoint code generation, and subsystem extension headers.

## Integration points
It integrates core network receive/transmit, TCP, UDP, IP, neighbor, TC, XDP, tunnel, bridge, CAN, PSP, and memory-pressure paths with a shared diagnostic reason namespace.

## Risks
Enum ordering and names are diagnostic ABI-like data for tracing and tooling. Adding reasons must preserve max/sentinel semantics and coordinate with generated reason string lists. Subsystem bits must not collide with core reasons.

## Test/build signals
Build signals include tracepoint and skb drop reason users. Runtime signals include drop monitor/trace output showing expected reason names and helper macros preserving intended first-reason behavior.
