# Research: sources/linux/net/xfrm/xfrm_replay.c

## Purpose

`xfrm_replay.c` implements anti-replay and outbound sequence-number management for XFRM states. It supports legacy 32-bit replay windows, bitmap-based replay state, Extended Sequence Number (ESN) replay state, asynchronous replay notifications to key managers, and special sequence assignment paths for XFRM offload/GSO.

## Important APIs and Data Structures

- `struct xfrm_state` provides the replay mode (`repl_mode`), legacy `replay`/`preplay`, ESN `replay_esn`/`preplay_esn`, replay thresholds, timers, stats, type flags, offload data, and audit context.
- `struct xfrm_replay_state` is the legacy replay state with sequence, output sequence, and bitmap.
- `struct xfrm_replay_state_esn` is used for both bitmap and ESN modes and includes `seq`, `seq_hi`, `oseq`, `oseq_hi`, replay window size, bitmap length, and bitmap words.
- Exported functions are `xfrm_replay_seqhi()`, `xfrm_replay_notify()`, `xfrm_replay_advance()`, `xfrm_replay_check()`, `xfrm_replay_recheck()`, `xfrm_replay_overflow()`, and `xfrm_init_replay()`.
- Notification events use `struct km_event`, `XFRM_MSG_NEWAE`, `XFRM_REPLAY_UPDATE`, and `XFRM_REPLAY_TIMEOUT`.

## Control Flow

`xfrm_init_replay()` selects the replay implementation for a state. If `x->replay_esn` is absent it uses legacy mode. If replay ESN storage exists and `XFRM_STATE_ESN` is set, it validates that inbound ESN replay windows are nonzero and selects ESN mode. Otherwise it selects bitmap mode. It also verifies that `replay_window` fits inside the supplied bitmap length.

Inbound replay validation starts at `xfrm_replay_check()`, which dispatches to legacy, BMP, or ESN checks. Legacy mode rejects sequence zero, packets older than the replay window, and packets already present in the 32-bit bitmap. BMP mode performs the same logical checks against the dynamically sized `replay_esn->bmp`. ESN mode additionally handles high-order sequence-number subspaces, including the case where the receive window spans a 32-bit wrap boundary. `xfrm_replay_recheck()` repeats validation after authentication; ESN recheck also compares the high sequence value stored in `XFRM_SKB_CB(skb)->seq.input.hi`.

After a packet is accepted, `xfrm_replay_advance()` updates the replay state. Newer packets slide the bitmap window and clear skipped positions; older packets set the corresponding bitmap bit. ESN advance computes wrap movement with `xfrm_replay_seqhi()` and calls `xfrm_dev_state_advance_esn(x)` so offload state can follow sequence-high changes.

Outbound sequence assignment starts at `xfrm_replay_overflow()`. Non-offload builds dispatch directly to legacy/BMP/ESN overflow helpers. Offload builds first check `xfrm_offload(skb)` and account for GSO segment counts by reserving a range of output sequence numbers. Overflow without `XFRM_SA_XFLAG_OSEQ_MAY_WRAP` audits and returns `-EOVERFLOW`; ESN mode advances `oseq_hi` and only overflows when the high word wraps too.

Replay notifications are throttled by `x->replay_maxdiff` and `x->replay_maxage`. The notify helpers compare current replay state to `preplay`, optionally defer with `XFRM_TIME_DEFER`, send `km_state_notify()` with `XFRM_MSG_NEWAE`, copy current state into preplay, and arm `x->rtimer` for timeout notifications.

## Dependencies

This file depends on `net/xfrm.h` for XFRM state, replay, audit, offload, stats, skb control block, and key-manager APIs. It uses byte-order helpers, timers/jiffies, optional `CONFIG_XFRM_OFFLOAD`, `skb_is_gso()`, `skb_shinfo(skb)->gso_segs`, and `xfrm_dev_state_advance_esn()` for device synchronization.

## Integration Points

- XFRM input code calls `xfrm_replay_check()`, `xfrm_replay_recheck()`, and `xfrm_replay_advance()` around authentication and packet acceptance.
- XFRM output code calls `xfrm_replay_overflow()` before encapsulation to reserve output sequence numbers.
- `xfrm_state.c` owns the replay timer callback and calls `xfrm_replay_notify()` when the timeout fires.
- Key manager listeners receive replay async events through `km_state_notify()`.
- Audit hooks record replay failures and output sequence overflow.
- Device offload drivers observe sequence data through `xfrm_offload(skb)` and ESN advance callbacks.

## Risks

- ESN wrap logic is subtle. Off-by-one errors around `bottom`, `seq_hi`, and windows spanning subspaces can reject valid packets or accept replays.
- Bitmap indexing depends on replay window size, bitmap length, modulo arithmetic, and word/bit conversion. `xfrm_init_replay()` is the main guard against bitmap overflow.
- Notification helpers require the state lock, as noted in comments. Calling them unlocked can race with replay state updates and timer changes.
- Offload/GSO sequence reservation must keep `XFRM_SKB_CB`, `xfrm_offload`, and `x->replay*` values consistent across multi-segment packets.
- Output sequence wrap behavior differs between legacy/BMP and ESN modes; policy flags such as `XFRM_SA_XFLAG_OSEQ_MAY_WRAP` are security-sensitive.

## Test/Build Signals

- Build with and without `CONFIG_XFRM_OFFLOAD`.
- Exercise inbound replay checks for sequence zero, duplicate packets, packets just inside/outside the replay window, and ESN wrap boundaries.
- Exercise outbound sequence overflow near `U32_MAX` for legacy/BMP and near `U64_MAX` for ESN.
- Test GSO offload sequence reservation with multi-segment packets and wrap-adjacent output sequence values.
- Verify async event throttling by varying `replay_maxdiff`, `replay_maxage`, and timer-triggered `XFRM_REPLAY_TIMEOUT`.
