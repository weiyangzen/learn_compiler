# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_adv_rss.c

## Purpose
This file implements advanced RSS configuration support for iavf ethtool flows. It translates driver-level packet header and hash-field bitmasks into virtchnl RSS configuration messages, finds existing RSS configs by header set, and logs human-readable RSS configuration results.

## Important APIs/Data Structures
- Public functions are `iavf_fill_adv_rss_cfg_msg`, `iavf_find_adv_rss_cfg_by_hdrs`, and `iavf_print_adv_rss_cfg`.
- Static helpers fill `virtchnl_proto_hdr` entries for IPv4, IPv6, TCP, UDP, SCTP, and GTP variants.
- `struct virtchnl_rss_cfg` and its nested `virtchnl_proto_hdrs` / `virtchnl_proto_hdr` are the output ABI passed to the PF.
- `struct iavf_adv_rss` entries are searched on `adapter->adv_rss_list_head` and printed for diagnostics.
- Header/hash bitmasks come from `iavf_adv_rss.h`.

## Control Flow
- `iavf_fill_adv_rss_cfg_msg` sets Toeplitz symmetric or asymmetric RSS algorithm, fixes tunnel level to outer headers, then appends at most one L3 header, one L4 header, and optional GTP-related headers according to the supplied bitmasks.
- Unsupported combinations such as multiple L3 or L4 protocols return `-EINVAL`; unsupported GTP variants return `-EINVAL` via the helper.
- GTP uplink/downlink/IP cases may append an IPv4 header with destination address hashing after the GTP header.
- `iavf_find_adv_rss_cfg_by_hdrs` linearly scans the adapter's advanced RSS list for an exact packet-header match.
- `iavf_print_adv_rss_cfg` builds a compact string describing protocol and selected hash fields, then logs action/result through the PCI device.

## Dependencies
- Includes `iavf.h`, which provides adapter definition, list heads, virtchnl definitions, and logging.
- Uses virtchnl protocol-header macros such as `VIRTCHNL_SET_PROTO_HDR_TYPE` and `VIRTCHNL_ADD_PROTO_HDR_FIELD_BIT`.

## Integration Points
- Called by iavf ethtool/RSS management paths before scheduling `IAVF_FLAG_AQ_ADD_ADV_RSS_CFG` or delete operations.
- Produces virtchnl RSS config payloads that the PF validates and programs.
- Uses `adapter->adv_rss_list_head` as the management list for configured advanced RSS entries.

## Risks
- `proto_hdrs->count` is incremented directly; callers must pass a zeroed or properly initialized `virtchnl_rss_cfg`.
- `iavf_print_adv_rss_cfg` uses a static buffer, so concurrent calls could interleave message construction.
- Only exact single L3 and single L4 selections are accepted; frontend validation should prevent unsupported combinations before reaching this helper.
- GTP cases implicitly add IPv4 destination hashing for some variants, which must match PF/firmware expectations.

## Test/Build Signals
- Build verifies that virtchnl RSS macros and advanced RSS bit definitions are available.
- Runtime signals include ethtool advanced RSS add/delete requests, PF acceptance or rejection of generated `virtchnl_rss_cfg`, and expected log messages for applied/failed configurations.
