# Research: sources/linux/net/hsr/hsr_forward.h

## Purpose
Declares the HSR/PRP forwarding API used by device, slave, and protocol operation code.

## Important APIs/Data Structures
- Declares `hsr_forward_skb()` for forwarding an skb from a given HSR port.
- Declares HSR and PRP tagged-frame creation and untagged-frame extraction helpers.
- Declares protocol drop and frame-info filling helpers.
- Uses `struct hsr_frame_info`, `struct hsr_port`, and `struct sk_buff`.

## Control Flow
No runtime flow exists in the header. It defines the interface implemented by `hsr_forward.c`.

## Dependencies
- Includes `<linux/netdevice.h>` and `hsr_main.h`.
- Depends on `struct hsr_frame_info` declared by `hsr_framereg.h`, which is included in implementation files before use.

## Integration Points
- `hsr_device.c` stores these functions in `hsr_proto_ops`.
- Slave receive code outside this work item is expected to call `hsr_forward_skb()`.

## Risks
- The header exposes low-level skb transformation functions; callers must pass initialized `hsr_frame_info` and valid port context.
- Prototype changes must remain synchronized with protocol ops initialization.

## Test/Build Signals
- Compile-time linkage with `hsr_forward.c` and `hsr_device.c`.
- No standalone tests are present.
