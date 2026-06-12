# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/mbx.c

## Purpose
`mbx.c` implements the VF-side mailbox transport used by ixgbevf to communicate with the physical function. It hides register locking, read-to-clear status bits, message buffer access, ACK polling, reset indication checks, and legacy versus newer mailbox ownership behavior behind `struct ixgbe_mbx_operations`.

## Important APIs/Data Structures
- Public wrappers: `ixgbevf_poll_mbx()` waits for and reads a PF message; `ixgbevf_write_mbx()` writes a VF request and waits for ACK.
- Operation tables: `ixgbevf_mbx_ops` and `ixgbevf_mbx_ops_legacy`.
- Internal primitives: `ixgbevf_read_mailbox_vf()`, `ixgbevf_obtain_mbx_lock_vf()`, `ixgbevf_release_mbx_lock_vf()`, `ixgbevf_write_mbx_vf()`, `ixgbevf_read_mbx_vf()`, and legacy variants.
- Status helpers: `ixgbevf_check_for_msg_vf()`, `ixgbevf_check_for_ack_vf()`, `ixgbevf_check_for_rst_vf()`, plus clear helpers for PF status, ACK, and reset bits.
- State lives in `struct ixgbe_mbx_info`: ops, stats, timeout, delay, cached `vf_mailbox`, and mailbox size.

## Control Flow
Initialization sets default timeout/delay, mailbox size, and stats. Write validates ops and size, obtains VF ownership of the mailbox register, clears stale PF message/ACK bits, writes DWORDs to `IXGBE_VFMBMEM`, increments Tx stats, sets `IXGBE_VFMAILBOX_REQ`, polls for PF ACK, and releases ownership. Read checks for `PFSTS`, clears it, copies DWORDs out of `IXGBE_VFMBMEM`, sets `IXGBE_VFMAILBOX_ACK`, and increments Rx stats. Poll helpers loop on `check_for_msg` or `check_for_ack` with `udelay()` until timeout. Legacy write/read differ by dropping VFU through a direct `REQ` or `ACK` write and by using a no-op release.

## Dependencies
- Includes `mbx.h` and `ixgbevf.h`.
- Uses register macros and constants from `regs.h`, `vf.h`, and `mbx.h`.
- Depends on kernel delay primitives and ixgbevf error constants such as `IXGBE_ERR_CONFIG`, `IXGBE_ERR_TIMEOUT`, `IXGBE_ERR_PARAM`, and `IXGBE_ERR_MBX`.

## Integration Points
- `vf.c` MAC operation methods send PF requests through `ixgbevf_write_mbx()` and `ixgbevf_poll_mbx()`.
- `ixgbevf_main.c` initializes legacy ops during probe/reset and switches to `ixgbevf_mbx_ops` when negotiated PF features support the newer mailbox flow.
- Reset detection feeds link checking and service/reset decisions through `mbx->ops.check_for_rst`.

## Risks
- Read-to-clear bits must be cached in `hw->mbx.vf_mailbox`; mishandling them can lose PF messages, ACKs, or reset events.
- Timeout values gate almost all PF communication. A zero timeout deliberately disables messaging but otherwise causes `IXGBE_ERR_CONFIG`.
- Legacy and non-legacy mailbox ownership semantics differ; selecting the wrong ops can deadlock or drop PF/VF messages.
- Callers that pass a message larger than `mbx->size` get `IXGBE_ERR_PARAM`; callers must size buffers to `IXGBE_VFMAILBOX_SIZE`.

## Test/Build Signals
- Compile verifies the two operation tables match `struct ixgbe_mbx_operations` and register macros are available.
- Runtime signals include mailbox stats (`msgs_tx`, `msgs_rx`, `acks`, `reqs`, `rsts`), successful PF ACKs, PF reset notification handling, and no mailbox timeout logs during probe/open/configuration.
