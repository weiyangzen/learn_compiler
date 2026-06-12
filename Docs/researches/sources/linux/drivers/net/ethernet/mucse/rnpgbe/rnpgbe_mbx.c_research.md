# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.c

## Purpose

`rnpgbe_mbx.c` implements the low-level PF-to-firmware mailbox transport for Mucse adapters. It reads/writes shared-memory and control windows, acquires/releases the PF mailbox lock, maintains request/ack counters, polls for firmware messages and acknowledgments, and initializes mailbox timing/state.

## Important APIs/data structures

- `mbx_data_rd32()`/`mbx_data_wr32()` access the firmware/PF shared-memory base.
- `mbx_ctrl_rd32()`/`mbx_ctrl_wr32()` access the firmware/PF control base.
- `mucse_obtain_mbx_lock_pf()` polls for `MUCSE_MBX_PFU` ownership.
- `mucse_read_mbx_pf()` copies a firmware message and increments PF ack.
- `mucse_write_mbx_pf()` writes a PF request, snapshots firmware ack, increments PF req, and sets request notification.
- Exported APIs are `mucse_poll_and_read_mbx()`, `mucse_write_and_wait_ack_mbx()`, and `mucse_init_mbx_params_pf()`.

## Control flow

- Initialization sets `delay_us`, `timeout_us`, initializes the mutex, snapshots firmware counters, clears PF control, and masks firmware/PF interrupts.
- Write path obtains the mailbox lock, copies request words into shared memory, snapshots current firmware ack, increments PF request count, releases the lock with request bit set, then polls until firmware ack changes.
- Read path polls until firmware request count changes, obtains the lock, copies response words out, clears the first shared-memory word as required by hardware, snapshots firmware request, increments PF ack, and releases the lock without request bit.
- Polling treats zeroed firmware counters or unchanged counters as no message/ack.

## Dependencies

- Depends on `rnpgbe_mbx.h` for offsets and bits.
- Uses `container_of()` to recover `struct mucse_hw` from `struct mucse_mbx_info`.
- Uses Linux `readl()`/`writel()`, `read_poll_timeout()`, `read_poll_timeout_atomic()`, and bitfield helpers.
- Assumes `rnpgbe_chip.c` has already assigned mailbox base offsets.

## Integration points

- Firmware command wrappers in `rnpgbe_mbx_fw.c` serialize higher-level commands through these transport APIs.
- Chip initialization calls `mucse_init_mbx_params_pf()` after selecting N500/N210 base addresses.
- Probe and reset behavior depend on mailbox acknowledgments to know firmware accepted requests.

## Risks

- `size` is interpreted as bytes and divided by four; non-word-aligned sizes would silently truncate.
- Lock acquisition uses atomic polling, so timeout values must be suitable for both normal and interrupt-like contexts.
- Counter wraparound is not explicitly handled beyond 16-bit increment semantics.
- Treating firmware counter zero as reset/no-message can mask real messages if firmware legitimately uses zero after wrap or reset.
- Direct MMIO offsets depend on correct board base selection.

## Test/build signals

- Build should resolve mailbox macros and bitfield helpers.
- Runtime signals include successful power-up ack, firmware sync response, reset response, and MAC-address response.
- Stress tests should repeatedly issue commands, exercise timeout paths, and validate request/ack counters after firmware reset.
