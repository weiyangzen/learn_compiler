# Research: sources/linux/include/net/x25device.h

## Purpose
This header provides the X.25 device receive-type helper used to stamp incoming skbs with their device and protocol.

## Important APIs/Data Structures
- `x25_type_trans()` is the only helper. It sets `skb->dev` and returns `htons(ETH_P_X25)`.

## Control Flow
Device receive code calls `x25_type_trans(skb, dev)` when classifying a frame as X.25. The helper records the receiving device in the skb and returns the Ethernet protocol identifier that upper layers use for X.25 dispatch.

## Dependencies
The header depends on skbuff, netdevice, and Ethernet protocol constants from `if_ether.h`. It assumes callers already validated that the frame belongs to X.25.

## Integration Points
X.25-capable link-layer drivers or LAPB integration paths use this helper before passing packets into the networking receive path.

## Risks
The helper performs no header parsing or length validation. Calling it for a non-X.25 frame will misclassify the skb. Device lifetime must be valid when assigning `skb->dev`.

## Test/Build Signals
Build signal is inclusion by X.25 device code. Runtime tests should verify protocol classification, correct `skb->dev` assignment, and receive dispatch into X.25 only for validated frames.
