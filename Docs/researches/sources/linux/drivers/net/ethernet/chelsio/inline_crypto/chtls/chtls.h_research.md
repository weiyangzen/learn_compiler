# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls.h

## Purpose
This header is the central private contract for the Chelsio inline TLS driver. It defines TLS key-context bitfields, work-request constants, driver state structures, skb control-block overlays, helper functions, and cross-file prototypes.

## Important APIs/Data Structures
- `struct chtls_dev` represents a registered TLS TOE device and stores low-level adapter info, listen hashes, TID/STID IDRs, queues, response skb caches, key bitmap, and device state.
- `struct chtls_sock` is per-offloaded-socket state, including TX queues, WR credit accounting, TID, L2T entry, adapter queues, windows, flags, and `struct chtls_hws`.
- `struct chtls_hws` stores TLS HW state: TX/RX keys, key length, MFS, SCMD values, TLS sequence counters, receive queues, and copied payload tracking.
- `struct ulp_skb_cb`, `struct wr_skb_cb`, and `struct blog_skb_cb` overlay `skb->cb` for transmit, receive, and backlog metadata.
- Public intra-driver prototypes include `chtls_sendmsg()`, `chtls_recvmsg()`, `chtls_listen_start()`, `chtls_setkey()`, `chtls_push_frames()`, and `free_tls_keyid()`.

## Control Flow
The inline helpers manage flag bits, convert `tls_toe_device` to `chtls_dev`, process CPL messages under socket locking/backlog rules, manage `chtls_sock` references, and choose direct versus L2T send in `send_or_defer()`.

## Dependencies
The header depends on Linux crypto, TLS, TCP, and TLS TOE APIs, plus Chelsio firmware, CPL, adapter, L2T, and crypto key-context definitions. It assumes the skb control block is available for Chelsio overlays.

## Integration Points
All CHTLS implementation files include this header. It connects the Linux TLS TOE registration layer, Chelsio ULD callbacks, socket protocol replacement, CPL handlers, and work-request construction.

## Risks
The skb control-block overlays are shared by many paths; incompatible use can corrupt metadata. `csk_flag()` suppresses flag reads when the connection is no longer inline, so callers must understand the difference from `csk_flag_nochk()`. Many structures include locks or refcounts whose ownership is enforced in implementation files rather than by the type system.

## Test/Build Signals
Builds should catch missing Chelsio or TLS definitions. Runtime validation should focus on correct socket protocol switching, skb control-block use, WR credit accounting, and TLS key lifecycle across TX, RX, close, and abort paths.
