# Research: sources/linux/net/batman-adv/bitarray.c

## Purpose
Provides sequence-number receive-window maintenance for batman-adv packet tracking. It decides whether an incoming sequence number advances, marks, resets, or leaves unchanged a fixed-size bitmap window.

## Important APIs/data structures
The exported function is `batadv_bit_get_packet(void *priv, unsigned long *seq_bits, s32 seq_num_diff, int set_mark)`. It operates on `seq_bits`, a `BATADV_TQ_LOCAL_WINDOW_SIZE` bitmap, and uses the private `batadv_bitmap_shift_left()` helper. `priv` is interpreted as `struct batadv_priv *` only for debug logging.

## Control flow
Small negative differences mark older packets still inside the receive window without shifting. Small positive differences shift the bitmap left and optionally mark the newest slot. Large positive differences inside `BATADV_EXPECTED_SEQNO_RANGE` reset the bitmap and log missed packets. Very old or wrapped/restarted sequence observations also reset the bitmap and log that the peer likely restarted.

## Dependencies
Uses Linux bitmap helpers and `batadv_dbg()` from `log.h`. Constants such as `BATADV_TQ_LOCAL_WINDOW_SIZE` and `BATADV_EXPECTED_SEQNO_RANGE` come from the batman-adv core headers included through `main.h`.

## Integration points
Sequence window logic is consumed by routing and duplicate-detection components that track received packets per originator or neighbor. The return value tells callers whether the window moved and therefore whether related state such as latest sequence number should be advanced or reset.

## Risks
Boundary conditions around signed `seq_num_diff`, expected wrap behavior, and the `set_mark` flag are critical. Incorrect handling can mark duplicates as fresh, drop valid packets after reboots, or lose history after large jumps.

## Test/build signals
Unit-style tests should cover negative in-window, positive in-window, large positive, and very old/wrapped values with `set_mark` both true and false. Build depends on bitmap APIs and debug logging macros being available.
