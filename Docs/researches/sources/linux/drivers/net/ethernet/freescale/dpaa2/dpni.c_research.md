# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpni.c

## Purpose
`dpni.c` implements Management Complex command wrappers for DPAA2 Network Interface objects. It exposes lifecycle, IRQ, buffer-pool/layout, link, MAC/VLAN filter, RX distribution, queue, congestion, statistics, QoS/flow-steering, shaping, offload, and PTP single-step controls to the DPAA2 Ethernet driver.

## Important APIs and Data Structures
- Public wrappers include `dpni_open/close`, `dpni_enable/disable/is_enabled/reset`, IRQ mask/status helpers, attributes, errors behavior, buffer layout, offload get/set, qdid/tx offset, link config/state, max frame length, promiscuous modes, MAC/VLAN filters, RX distribution, queue set/get, statistics, taildrop, API version, FS/QoS entries, TX shaping, and PTP single-step config.
- `dpni_prepare_key_cfg()` serializes a `struct dpkg_profile_cfg` into the firmware key-configuration buffer used by RSS/hash/flow-steering/QoS.
- All command transport uses `struct fsl_mc_command`, `mc_encode_cmd_header()`, and `mc_send_command()`.
- Semantic request/response structures are declared in `dpni.h`; wire payload structures and bitfield helpers are declared in `dpni-cmd.h`.

## Control Flow
- Most functions follow the same synchronous MC wrapper sequence: initialize a zeroed command, encode the DPNI command ID and token, fill command params, send, and decode response params on success.
- `dpni_prepare_key_cfg()` iterates over configured DPKG extracts, converts each extraction and its masks into command-buffer format, and returns an error for unsupported extraction types or invalid profile shape.
- Pool setup encodes up to `DPNI_MAX_DPBP` buffer pools, backup-pool bits, buffer sizes, and pool-priority/association information.
- Queue and distribution functions marshal traffic-class, flow, queue type, destination, user context, FLC, stash/hold-active, key configuration IOVA, miss action, and default flow/action fields.
- QoS and flow-steering entry functions pass key/mask/result buffers through DMA IOVAs and encode action configuration such as destination flow ID, FLC, and stash controls.
- Getters decode little-endian scalar fields and bit-packed booleans from firmware responses back into public `dpni_*` structures.

## Dependencies
- Includes `linux/kernel.h`, `linux/errno.h`, `linux/fsl/mc.h`, and local `dpni.h`/`dpni-cmd.h`.
- Depends on `dpkg.h` indirectly through `dpni.h` for key extraction profiles.
- Relies on callers to allocate/map DMA buffers for key configuration, QoS/FS keys and masks, congestion contexts, and batched objects passed by IOVA.
- Used by the DPAA2 Ethernet data path and setup code outside this subset.

## Integration Points
- Ethernet driver setup uses DPNI wrappers to allocate RX buffer pools, configure buffer layout/headroom, set queues to DPIO destinations, enable offloads, set link/max-frame/MAC filters, and read statistics.
- RSS/hash and flow steering integrate through `dpni_prepare_key_cfg()` plus RX distribution and FS/QoS commands.
- Link and IRQ wrappers connect MC events with Linux netdev carrier/link handling.
- Queue and congestion APIs connect DPAA2 hardware queueing with NAPI/DPIO channels and flow control.
- PTP single-step configuration supports timestamping features in hardware/firmware that understand the single-step command payloads.

## Risks
- Wrapper functions generally trust caller-provided structure values; invalid traffic classes, flow IDs, pool counts, DMA IOVAs, option masks, or unsupported offloads are mainly caught by firmware.
- Key-profile serialization is ABI sensitive: extraction type, header index, mask count, and field encodings must match firmware expectations exactly.
- Command payloads contain many bit-packed fields; missing zero initialization or incorrect shifts would produce subtle hardware misconfiguration.
- DMA-backed key/rule/statistic buffers must remain valid until firmware consumes them; this file cannot enforce lifetime.
- API version compatibility is exposed but not globally enforced here; higher-level code must gate newer commands/options against firmware support.

## Test/Build Signals
- Build requires `dpni.h`, `dpni-cmd.h`, `dpkg.h`, and FSL MC headers to remain synchronized.
- Unit-style ABI tests can validate `dpni_prepare_key_cfg()` output for known DPKG profiles and masks.
- Hardware tests should exercise lifecycle, queue setup, RX/TX traffic, link state, IRQ status clearing, MAC/VLAN filters, RSS/hash distribution, QoS/FS add/remove, congestion notifications, taildrop, statistics, offload toggles, shaping, and PTP single-step get/set.
- Error-path tests should pass out-of-range pool counts, invalid traffic classes, unsupported offloads, and bad DMA mappings to confirm firmware errors propagate without corrupting driver state.
