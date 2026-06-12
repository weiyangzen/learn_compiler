# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_data.c

## Purpose

This file implements rmnet MAP data helpers: checksum metadata processing for downlink and uplink packets, MAP header insertion, frame deaggregation, MAPv5 next-header handling, and optional uplink packet aggregation.

## Important APIs/Data Structures

- `rmnet_map_add_map_header()` prepends a MAP header, computes optional padding, and marks MAPv5 next-header presence when configured.
- `rmnet_map_deaggregate()` copies one MAP packet out of an aggregated skb and advances the source skb.
- `rmnet_map_checksum_downlink_packet()` validates downlink checksum trailers and marks packets eligible for `CHECKSUM_UNNECESSARY`.
- `rmnet_map_checksum_uplink_packet()` creates v4 or v5 uplink checksum metadata for hardware checksum offload.
- `rmnet_map_process_next_hdr_packet()` validates and consumes MAPv5 checksum next-header metadata.
- `rmnet_map_tx_aggregate()`, `rmnet_map_update_ul_agg_config()`, `rmnet_map_tx_aggregate_init()`, and `rmnet_map_tx_aggregate_exit()` manage egress aggregation state in `struct rmnet_port`.

## Control Flow

- Downlink checksum validation starts after `rmnet_handlers.c` pulls the MAP header and sets `skb->protocol`; IPv4 and IPv6 helpers validate protocol, fragmentation, checksum fields, and pseudo-header relationships.
- Uplink checksum generation pushes a checksum metadata header before the MAP header and either requests hardware offload or records software checksum fallback.
- Deaggregation calculates the next packet length from the MAP header plus checksum trailer or v5 next-header size, allocates a new skb, copies one packet, and pulls the original skb forward for the next iteration.
- MAPv5 next-header processing verifies the checksum-offload header type, updates checksum stats, optionally marks the skb checksum as unnecessary, and pulls the v5 header.
- Aggregation either bypasses sparse traffic, creates an expandable aggregate skb, appends later packets as a frag list, and flushes on byte/count/time limits via hrtimer and workqueue.

## Dependencies

- Uses IP, IPv6, TCP, UDP, checksum, bitfield, hrtimer, workqueue, and skb APIs from the kernel networking stack.
- Depends on MAP structures, flags, and checksum metadata formats from `<linux/if_rmnet.h>` and `rmnet_map.h`.
- Depends on rmnet port configuration and stats structures from `rmnet_config.h`.
- Uses `rmnet_vnd` statistics indirectly through `struct rmnet_priv` and transmit drop accounting.

## Integration Points

- Called from `rmnet_handlers.c` during both ingress and egress MAP processing.
- Aggregation settings are exposed through `rmnet_vnd.c` ethtool coalescing operations.
- Initialization and cleanup must be tied to `struct rmnet_port` lifetime so timers/workqueues do not outlive the port.
- Checksum statistics are visible through rmnet ethtool stats in `rmnet_vnd.c`.

## Risks

- The checksum code assumes simple IPv6 packets without extension headers and does not offload fragmented IPv4 packets.
- Deaggregation copies packet data into new skbs and can fail under memory pressure, causing packet loss.
- MAPv5 packets without expected next-header metadata are rejected when ingress checksum v5 is configured.
- Aggregation state is protected by `agg_lock` and split between hrtimer/workqueue and transmit context; ownership errors can leak or double-free aggregated skbs.
- Size/count/time aggregation settings are runtime configurable, so bounds enforced by callers must remain consistent with the assumptions here.
- The file contains duplicated `return 0;` lines in the MAPv5 next-header function; harmless, but it signals an area to avoid careless edits.

## Test/Build Signals

- Build signal: this file requires IPv4/IPv6 checksum helpers, bitfield helpers, hrtimer, and workqueue APIs.
- Runtime downlink signal: valid checksum trailers increment `csum_ok` and mark RX checksum unnecessary when enabled.
- Runtime uplink signal: `CHECKSUM_PARTIAL` TCP/UDP packets should produce MAP checksum metadata and increment hardware checksum stats.
- Aggregation signal: ethtool TX aggregation settings should affect flush behavior by frame count, byte count, and timer.
- Failure signals: malformed MAP lengths, invalid next-header type, unsupported protocol, fragments, and allocation failures should drop or fall back without memory leaks.
