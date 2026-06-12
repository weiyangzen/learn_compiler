# Research: sources/linux/net/batman-adv/multicast.h

## Purpose
`multicast.h` defines the multicast forwarding mode contract and declares the multicast optimization APIs used by mesh transmit, netlink, originator cleanup, and native multicast packet forwarding. It also provides no-op/drop stubs when `CONFIG_BATMAN_ADV_MCAST` is disabled.

## Important APIs and Data Structures
- `enum batadv_forw_mode` defines four forwarding outcomes: classic broadcast, multiple unicasts, native batman-adv multicast, or no forwarding/drop.
- Enabled-build declarations expose multicast mode selection, unicast fanout send, init/free, netlink mesh info, multicast flag dump, originator purge, tracker TVLV handling, multicast packet header length calculation, native multicast header push, and native multicast send.
- Disabled-build stubs preserve call-site compilation while returning broadcast mode, operation-not-supported, or consumed-drop behavior as appropriate.

## Control Flow
- With multicast enabled, control flows into `multicast.c` for policy/state decisions and into `multicast_forw.c` for native packet construction and forwarding.
- With multicast disabled, mode selection always returns broadcast, init/free/purge are empty, mesh netlink info is omitted, flag dump returns `-EOPNOTSUPP`, and send helpers free the skb and report drop.

## Dependencies
- Includes `main.h` and kernel netlink, skb, and type headers.
- Depends on `struct batadv_priv`, `struct batadv_orig_node`, `struct sk_buff`, and `struct netlink_callback` definitions.
- The native multicast declarations depend on packet structures from UAPI headers included via `main.h`.

## Integration Points
- `mesh-interface.c` uses this header to choose and execute multicast forwarding from the transmit path without needing feature-specific preprocessor branches.
- `main.c` calls `batadv_mcast_init()` and `batadv_mcast_free()` unconditionally thanks to stubs.
- `originator.c` can call `batadv_mcast_purge_orig()` unconditionally.
- `netlink.c` uses `batadv_mcast_mesh_info_put()` and `batadv_mcast_flags_dump()` through this interface.

## Risks
- Disabled-build stubs consume skbs in send helpers; call sites must not reuse skb after multicast send regardless of config.
- `BATADV_FORW_NONE` represents a local drop decision, so callers must handle skb ownership correctly.
- The header hides significant feature-dependent behavior behind identical function names; tests need both config paths to catch ownership and return-code assumptions.

## Test and Build Signals
- Build validation should cover `CONFIG_BATMAN_ADV_MCAST=y` and `CONFIG_BATMAN_ADV_MCAST=n`.
- API-level tests should confirm transmit code handles all enum modes, disabled stubs free skbs where documented, and netlink multicast flag dumps report unsupported when the feature is absent.
