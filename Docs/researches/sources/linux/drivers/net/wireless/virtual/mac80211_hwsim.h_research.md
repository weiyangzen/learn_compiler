# Research: sources/linux/drivers/net/wireless/virtual/mac80211_hwsim.h

## Purpose
`mac80211_hwsim.h` defines the public protocol shared by the mac80211 hwsim kernel driver and userspace or virtio peers. It documents generic-netlink commands, attributes, TX control/status flags, rate structures, and peer-measurement/rate-info encodings used to create radios, forward simulated frames, report TX status, and exchange PMSR results.

## Important APIs/Data Structures
- `enum hwsim_tx_control_flags` carries per-frame TX requirements and status: request TX status, suppress ACK waits, and report ACK success.
- `enum hwsim_commands` defines the hwsim command set: register medium handler, exchange frames, report TX info, create/delete/get radios, add/delete receiver MAC addresses, start/abort/report PMSR.
- `enum hwsim_attrs` defines all generic-netlink attributes used by the command set, including transmitter/receiver addresses, frame payload, flags, rates, cookies, radio configuration, interface/cipher support, MLO, PMSR, multi-radio, NAN, and background-radar options.
- `struct hwsim_tx_rate` and `struct hwsim_tx_rate_flag` serialize mac80211 retry-rate indexes/counts and translated rate-control flags for userspace.
- `enum hwsim_rate_info_attributes` mirrors the nested rate information needed in PMSR results.
- `HWSIM_RATE_INFO_ATTR_MAX`, `HWSIM_ATTR_MAX`, and command compatibility aliases bound userspace-visible parsing.

## Control Flow
The header has no executable control flow. Its enums and packed structures define how `mac80211_hwsim.c` serializes events and how userspace or virtio responders must parse and reply. A typical userspace flow is: send `HWSIM_CMD_REGISTER`, receive `HWSIM_CMD_FRAME` with transmitter, frame, flags, rates, frequency, and cookie, forward or drop the frame, then return `HWSIM_CMD_TX_INFO_FRAME` with the same cookie and TX status data. Radio lifecycle flows use `HWSIM_CMD_NEW_RADIO`, `HWSIM_CMD_DEL_RADIO`, and `HWSIM_CMD_GET_RADIO`.

## Dependencies
- Kernel bit macros and 802.11 types included before or alongside this header in the implementation.
- Generic-netlink/nl80211 conventions for attribute numbering, nested attributes, and multicast command behavior.
- Userspace tools depend on the numeric stability of command and attribute values.

## Integration Points
- Included directly by `mac80211_hwsim.c`.
- Consumed conceptually by `wmediumd` and similar userspace simulators that speak the `MAC80211_HWSIM` generic-netlink protocol.
- The virtio path in `mac80211_hwsim.c` reuses these same command and attribute payloads.
- PMSR definitions bridge hwsim messages to nl80211 peer-measurement data structures.

## Risks
- Reordering enum values would break userspace ABI compatibility; new commands/attributes should be appended before the max sentinel.
- Attribute documentation and implementation policy must remain synchronized or userspace will provide malformed messages that fail late.
- Packed TX-rate structures must stay layout-compatible with userspace decoders.
- The file contains compatibility aliases for create/destroy radio commands; removing them can break older consumers even if kernel code no longer uses those names.

## Test/Build Signals
- Build signals are primarily compile-time: missing enum values or structure fields surface in `mac80211_hwsim.c`.
- ABI signals come from userspace hwsim tools continuing to register, create/delete radios, exchange frames, and report TX status successfully.
- PMSR-specific validation should cover nested rate-info and FTM result attributes because those have deeper policy parsing in the implementation.
