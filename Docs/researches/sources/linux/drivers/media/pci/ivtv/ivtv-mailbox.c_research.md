# Research: sources/linux/drivers/media/pci/ivtv/ivtv-mailbox.c

## Purpose
Implements firmware mailbox command submission for the cx2341x encoder, decoder, and OSD firmware. It serializes access to firmware mailboxes, caches repeatable commands, waits for results, and exposes varargs helpers.

## Important APIs/Data Structures
Exports `ivtv_api`, `ivtv_vapi_result`, `ivtv_vapi`, `ivtv_api_func`, `ivtv_api_get_data`, and `ivtv_mailbox_cache_invalidate`. Important data includes `struct ivtv_mailbox_data`, `struct ivtv_mailbox`, the per-command `api_info` table, mailbox flags, busy bitmaps, and `itv->api_cache`.

## Control Flow
`ivtv_api_call` validates command and argument counts, clears unused data words, checks the API cache, selects encoder or decoder mailbox data, claims a mailbox, writes command/data/timeout fields, optionally records the cache, and waits for firmware completion if required. DMA commands use special mailbox selection and do not wait for a normal result. Failures may clear all mailboxes and retry once via `ivtv_api`.

## Dependencies
Depends on `ivtv-driver.h`, cx2341x command constants, register I/O helpers, `jiffies`, sleep helpers, bit operations, and firmware mailbox memory mappings.

## Integration Points
Nearly every ivtv module uses these helpers for firmware control: streams, ioctl, VBI setup, framebuffer, YUV, and IRQ paths. `ivtv_api_get_data` is specifically for non-sleeping IRQ contexts.

## Risks
Mailbox state is shared with firmware and concurrent driver paths. Incorrect wait flags can sleep in atomic context or return before firmware is done. Cache invalidation is necessary when firmware state may have changed outside cached assumptions.

## Test/Build Signals
Runtime signals include firmware ping/version commands succeeding, no persistent `No free mailbox` warnings, correct behavior after cache invalidation, and DMA mailbox commands completing under capture/decode load.
