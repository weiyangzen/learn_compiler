# Research: sources/linux/net/atm/pppoatm.c

## Purpose
`pppoatm.c` implements RFC2364 PPP over ATM/AAL5 as an ATM backend and PPP channel provider. It binds an already connected ATM VCC to PPP, adds/removes VC or LLC encapsulation, forwards received AAL5 PDUs into `ppp_generic`, and handles PPP transmit wakeups through ATM flow control.

## Important APIs/Data Structures
The key private object is `struct pppoatm_vcc`, which stores the ATM VCC, previous VCC callbacks, encapsulation mode, PPP channel, in-flight packet counter, blocked flag, and wakeup tasklet. Important functions include `pppoatm_assign_vcc`, `pppoatm_push`, `pppoatm_pop`, `pppoatm_send`, `pppoatm_may_send`, and `pppoatm_ioctl`. The module registers a `struct atm_ioctl` handler.

## Control Flow
`ATM_SETBACKEND` with `ATM_BACKEND_PPP` calls `pppoatm_assign_vcc`, which validates encapsulation, allocates state, registers a PPP channel, replaces `atmvcc->push/pop/release_cb`, takes module ownership, and replays queued receive packets. Receive path `pppoatm_push` decapsulates LLC or autodetects encapsulation before calling `ppp_input`. Transmit path `pppoatm_send` may strip PPP protocol compression, add LLC header, checks ATM credit and an in-flight limit, accounts TX, and invokes the ATM VCC send hook. `pppoatm_pop` and `pppoatm_release_cb` clear blocking and schedule PPP output wakeups.

## Dependencies
The file depends on ATM device/VCC APIs, PPP generic channel APIs, skbuff manipulation, tasklets, capabilities, `common.h` for `vcc_process_recv_queue`, and the ATM ioctl extension list in `ioctl.c`.

## Integration Points
Userspace first connects an ATM socket, then selects the PPP backend through ATM ioctl. PPP generic sees the module as a `ppp_channel_ops` provider. ATM device drivers still perform actual PDU transmission through the original VCC send callback. The old push/pop/release callbacks are restored on unassignment.

## Risks
The in-flight counter deliberately uses negative values so `atomic_inc_not_zero` can represent a two-packet queue; off-by-one changes can deadlock or overrun ATM buffers. Wakeup behavior relies on PPP channel locking and the `BLOCKED` bit memory-ordering comments. Autodetection has documented RFC2364 limitations because PPP lacks teardown hints for encapsulation mismatch.

## Test/Build Signals
Build signals include successful module compilation and exported PPP/ATM symbol resolution. Runtime signals are `ATM_SETBACKEND` success on a connected VCC, valid `PPPIOCGCHAN/PPPIOCGUNIT`, bidirectional PPP frames in VC and LLC modes, sane wakeups under transmit pressure, and clean socket close restoring original callbacks without leaks.
