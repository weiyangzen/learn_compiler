# Research: sources/linux/arch/sparc/kernel/viohs.c

## Purpose
This file implements the LDOM VIO handshake helper layer on top of LDC channels. It negotiates protocol version, attributes, descriptor rings, and ready state for VIO network/disk style devices.

## Important APIs/Data Structures
- Transport helpers: `vio_ldc_send()`, `vio_ldc_alloc()`, `vio_ldc_free()`, `vio_port_up()`.
- State-machine entry points: `vio_link_state_change()`, `vio_control_pkt_engine()`, `vio_validate_sid()`, and `vio_send_sid()`.
- Handshake packet helpers: `send_version()`, `send_dreg()`, `send_rdx()`, `send_attr()`.
- Core state lives in `struct vio_driver_state`, especially `hs_state`, `dr_state`, `ver`, `_local_sid`, `_peer_sid`, `drings[]`, and `desc_buf`.

## Control Flow
- Link-up initializes handshake and requested ring-registration bits by device class, then sends version info.
- Incoming control packets are dispatched by `stype_env` into version, attribute, dring register/unregister, or RDX handlers.
- Version negotiation converges on the highest mutually supported minor version for a compatible major version.
- Attribute exchange marks `VIO_HS_GOT_ATTR` and may trigger TX dring registration.
- Dring ACK/NACK handling updates RX/TX registration state and may send `RDX` once all required rings are ready.
- When `hs_state` crosses into `VIO_HS_COMPLETE`, the driver's `handshake_complete()` callback fires.
- Failures reset state, free descriptor buffers, and disconnect the LDC channel.

## Dependencies
- Depends on `asm/ldc.h` transport services, `asm/vio.h` message formats, timers, spinlocks, and scheduling/clock helpers.
- Optional driver callbacks in `struct vio_driver_ops` are required for several device classes.

## Integration Points
- Works with `vio.c`-created `struct vio_dev` instances and channel metadata.
- Individual VIO drivers call `vio_driver_init()` and then rely on this file for the transport-level state machine.
- SID validation exists partly to hide Solaris virtual-disk-server quirks from upper drivers.

## Risks
- The handshake is stateful and asymmetric across device classes; small logic changes can deadlock protocol bring-up.
- Descriptor-ring buffer ownership is manual and reset-heavy, so leaks or stale identifiers are easy failure modes.
- SID workarounds encode peer-specific behavior; protocol cleanup elsewhere could accidentally break compatibility.

## Test/Build Signals
- Exported symbols show this file is a shared helper library for multiple VIO drivers.
- Timer-based reconnect and LDC state transitions are clear runtime exercise points.
- Validation logic branches on negotiated version `>= 1.6`, indicating protocol-version-sensitive behavior worth regression testing.

