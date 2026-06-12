# Research: sources/linux/net/netfilter/xt_connlabel.c

## Purpose
`xt_connlabel.c` implements the `connlabel` match, testing and optionally setting bit labels on conntrack entries.

## Important APIs/Data Structures
It consumes `struct xt_connlabel_mtinfo` with a label bit and option flags `XT_CONNLABEL_OP_INVERT` and `XT_CONNLABEL_OP_SET`. Runtime uses `struct nf_conn_labels` from `nf_ct_labels_find()`.

## Control Flow
Runtime gets conntrack and label storage. If the bit is set, it matches unless inverted. If the bit is unset and SET is configured, it atomically sets the bit, caches an `IPCT_LABEL` event, and matches unless inverted. Missing conntrack or labels returns the inverted result. Checkentry validates options, acquires conntrack, and reserves label storage for the requested bit with `nf_connlabels_get()`; destroy releases labels and conntrack.

## Dependencies
The file depends on x_tables, nf_conntrack, conntrack event cache, and conntrack labels.

## Integration Points
It registers `connlabel` for `NFPROTO_UNSPEC`, allowing rules to tag flows for later matches or userspace observation.

## Risks
Missing label extension changes behavior based on inversion. SET mutates conntrack state from a match, so rule ordering matters. Label bit reservation and conntrack references must unwind together on checkentry failure.

## Test/Build Signals
Build with conntrack labels. Test invalid options, label reservation failures, match-only and set modes, inversion, event generation, missing conntrack, and destroy cleanup.
