# Research: sources/linux/sound/pci/mixart/mixart_core.c

## Purpose
This file implements the low-level miXart mailbox transport and interrupt handling. It sends request frames to embedded firmware, receives answers and notifications, wakes blocking senders, processes nonblocking command completions, handles timer notifications for PCM period accounting, and masks/unmasks device interrupts.

## Important APIs and Data Structures
Public APIs are `snd_mixart_send_msg()`, `snd_mixart_send_msg_wait_notif()`, `snd_mixart_send_msg_nonblock()`, `snd_mixart_interrupt()`, `snd_mixart_threaded_irq()`, `snd_mixart_init_mailbox()`, `snd_mixart_exit_mailbox()`, and `snd_mixart_reset_board()`.

Internal helpers are `retrieve_msg_frame()`, `get_msg()`, `send_msg()`, and `snd_mixart_process_msg()`. The mailbox uses frame-address FIFOs in BAR0, frame types encoded in the low two bits, and a manager-level `pending_event` plus `msg_sleep` wait queue for the single blocking waiter. `mixart_msg_data` is a shared 512-byte scratch buffer for interrupt-side message payloads.

## Control Flow
Blocking send uses `snd_mixart_send_msg()`: under `msg_lock`, it fills an inbound free frame, records the frame address as `pending_event`, posts it to firmware, sleeps up to `MSG_TIMEOUT_JIFFIES`, then reads the answer frame with `get_msg()`. `snd_mixart_send_msg_wait_notif()` is similar but waits for a caller-supplied notification event instead of the answer frame. `snd_mixart_send_msg_nonblock()` posts a request without marking it pending and increments `msg_processed` so a later answer can be drained by the IRQ thread.

The hard IRQ handler verifies the outbound doorbell interrupt, masks further interrupts, clears the doorbell/status registers, and wakes the threaded IRQ. The threaded handler drains all posted outbound frames. Command frames are read and interpreted; timer notifications decode stream buffer IDs, update `mixart_stream` period counters, and call `snd_pcm_period_elapsed()` outside the manager lock. Trace reports are converted back to text on little-endian hosts. Notify/answer frames either wake the blocking waiter if they match `pending_event` or are queued into `msg_fifo` and processed as nonblocking completions.

Mailbox init clears resource-protection words and enables outbound doorbell interrupts if an IRQ is present. Exit masks interrupts, and board reset writes the BAR1 reset register.

## Dependencies
This file depends on Linux interrupt, mutex, PCI, and I/O APIs; ALSA core; `mixart.h` for manager/stream structures and notification masks; `mixart_hwdep.h` for BAR/register offsets and endian accessors; and `mixart_core.h` for message IDs and protocol structures.

## Integration Points
`mixart.c`, `mixart_hwdep.c`, and `mixart_mixer.c` call the exported send functions to communicate with firmware. `mixart.c` installs the IRQ handlers during PCI probe. PCM trigger uses nonblocking sends, while stream prepare, clock, pipe, firmware enumeration, and mixer updates mostly use blocking sends. Timer notifications integrate firmware sample positions with ALSA period wakeups.

## Risks
Only one blocking message or notification can be pending at a time; callers must respect the mailbox serialization. `mixart_msg_data` is global to this translation unit, so interrupt processing must stay serialized by the manager lock. `send_msg()` requires request sizes to be 4-byte aligned and writes payload words by casting `void *` to `u32 *`. The nonblocking FIFO has fixed size 16 and no explicit overflow check. Timeout handling leaves the firmware-side answer frame state to later cleanup paths, so repeated timeouts could desynchronize the mailbox.

## Test and Build Signals
Build signals include successful references from all miXart files to the exported mailbox and IRQ functions. Runtime signals include successful blocking replies, expected notification wakeups around pipe start synchronization, nonblocking trigger completions without `msg_processed` stalls, timer notifications producing PCM period elapsed callbacks, and trace messages that remain readable on little-endian systems.
