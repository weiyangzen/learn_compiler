# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_mbox.c

## Purpose

This file implements the raw Octeon EP host-to-firmware control mailbox over BAR memory. It validates firmware readiness, discovers queue layout, publishes host status/version, and sends or receives scatter-gather messages through circular queues in MMIO memory.

## Important APIs and Data Structures

- `octep_ctrl_mbox_init()` validates magic/status, reads firmware version bounds and BAR memory size, initializes queue metadata and locks, writes host version, and marks host ready.
- `octep_ctrl_mbox_send()` writes one message header plus scatter-gather payload buffers to the host-to-firmware queue.
- `octep_ctrl_mbox_recv()` reads one message header plus payload into caller-provided buffers from the firmware-to-host queue.
- `octep_ctrl_mbox_uninit()` clears host version/status and destroys queue mutexes.
- Internal helpers compute circular queue increment, space, and depth and copy data across wrap boundaries with `memcpy_toio()` and `memcpy_fromio()`.

## Control Flow

Initialization expects firmware to have populated BAR memory with a magic number, ready status, queue sizes, and firmware version range. Send takes the H2F lock, reads producer/consumer indices, checks space, writes header and payload fragments with wrap handling, updates producer, and releases the lock. Receive takes the F2H lock, checks that at least a header is available, reads header and payload fragments, updates consumer, and releases the lock. Uninit writes invalid host status after clearing host version.

## Dependencies

The file depends on Linux MMIO, mutex, errno, PCI, jiffies/scheduling headers, and common Octeon EP headers: `octep_ctrl_mbox.h`, `octep_config.h`, and `octep_main.h`. It relies on firmware and hardware honoring the documented BAR memory layout.

## Integration Points

`octep_ctrl_net.c` initializes and uses this mailbox to carry typed network-control messages. Hardware setup files populate `conf->ctrl_mbox_cfg.barmem_addr`, which becomes `mbox->barmem`. OEI/control mailbox work paths poll `octep_ctrl_mbox_recv()` for firmware responses and notifications.

## Risks

Queue space/depth helpers use `abs(pi - ci) % sz`, which assumes producer/consumer behavior and index ranges match the firmware protocol. Send validates null `mbox`/`msg`, but receive assumes a valid mailbox pointer. Message receive trusts the caller's scatter-gather buffer sizes and the firmware-reported payload size. BAR memory status and queue indices are shared with firmware, so ordering barriers and ready-state sequencing are important. The timeout constants are defined here but response waiting is implemented in the typed control layer.

## Test and Build Signals

Build signals include successful compilation with mailbox headers and common driver types. Runtime signals include "Init successful" and "Uninit successful" logs, host/firmware status transitions in BAR memory, successful control-plane commands, and `-EAGAIN` when queues are full or empty rather than data corruption.
