# Research: sources/linux/include/net/netfilter/nf_conntrack_labels.h

## Purpose
This header defines the conntrack labels extension used to attach bit labels to flows.

## Important APIs and Data Structures
`struct nf_conn_labels` stores label bits up to `NF_CT_LABELS_MAX_SIZE`. Helpers find or add the labels extension. APIs replace label bitsets with masks and get/put per-net label bit usage; disabled configs provide no-op get/put stubs.

## Control Flow
A rule or userspace operation ensures the labels extension exists, then replaces selected bits according to a mask. Per-net get/put tracks label bit allocation or module use around label consumers.

## Dependencies
It depends on conntrack extensions, xt connlabel UAPI size constants, bit operations, and optional `CONFIG_NF_CONNTRACK_LABELS`.

## Integration Points
It integrates nftables/iptables connlabel matching and ctnetlink label manipulation with conntrack objects.

## Risks
Masking must update only intended bits. Label extension absence must be handled, and label bit get/put balancing matters for per-net cleanup.

## Test and Build Signals
Build signals include labels enabled and disabled configs. Runtime signals include labels added/replaced on flows and rules matching expected bits.
