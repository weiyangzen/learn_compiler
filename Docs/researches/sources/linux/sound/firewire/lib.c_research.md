# Research: sources/linux/sound/firewire/lib.c

## Purpose

Implements a shared synchronous FireWire transaction helper for ALSA FireWire audio drivers.

## Important APIs and Data Structures

Exports `snd_fw_transaction()`, which wraps `fw_run_transaction()` with generation/node lookup, retry handling, optional fixed-generation behavior, and optional quiet errors.

## Control Flow

The function selects the current generation unless `FW_FIXED_GENERATION` is supplied, performs the transaction, returns success on `RCODE_COMPLETE`, returns `-EAGAIN` for fixed-generation mismatch, returns `-EIO` for permanent or repeated failures, and sleeps 20 ms between transient retries.

## Dependencies

Depends on Linux FireWire core APIs, device logging, delay helpers, and `rcode_is_permanent_error()` from `lib.h`.

## Integration Points

Used throughout the listed drivers for device register reads/writes and command transport. It centralizes FireWire retry semantics.

## Risks

Only three tries are attempted. Non-fixed generation transactions can transparently retry after bus reset, which is useful but can mask timing-sensitive state changes. Permanent error classification is intentionally narrow.

## Test and Build Signals

Signals include exported symbol linkage, successful register transactions, quiet suppression where requested, and expected `-EAGAIN` on fixed-generation races.
