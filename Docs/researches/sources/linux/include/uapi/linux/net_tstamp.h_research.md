# Research: sources/linux/include/uapi/linux/net_tstamp.h

## Purpose
This header defines socket timestamping flags, transmit timestamp types, hardware timestamp configuration structures, and provider/qualifier enums. The leading source comment describes: Userspace API for hardware time stamping of network packets Author: Patrick Ohly <patrick.ohly@intel.com>.

## Important APIs/Data Structures
Exported structs include `so_timestamping`, `hwtstamp_config`, `scm_ts_pktinfo`, `sock_txtime`. Named enums include `hwtstamp_provider_qualifier`, `hwtstamp_flags`, `hwtstamp_tx_types`, `hwtstamp_rx_filters`, `txtime_flags`. The header exports 2 object-like macros and 0 function-like helper macros; dominant macro families are `HWTSTAMP_FLAG` (1), `SOF_TIMESTAMPING` (1). Representative macros: `SOF_TIMESTAMPING_TX_RECORD_MASK` = `(SOF_TIMESTAMPING_TX_HARDWARE | \`, `HWTSTAMP_FLAG_BONDED_PHC_INDEX` = `HWTSTAMP_FLAG_BONDED_PHC_INDEX`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/socket.h>   /* for SO_TIMESTAMPING */`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/net_tstamp.h_research.md`; no checklist state is modified.
