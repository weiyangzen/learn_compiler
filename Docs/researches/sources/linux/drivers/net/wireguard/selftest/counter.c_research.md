# Research: sources/linux/drivers/net/wireguard/selftest/counter.c

## Purpose
This DEBUG-only selftest validates WireGuard receive replay-counter window behavior.

## Important APIs/Data Structures
- `wg_packet_counter_selftest()` is the exported test entry point.
- Test cases feed counters to the same validation logic used for data packet replay protection.
- The tested state is `struct noise_replay_counter` from `noise.h`.

## Control Flow
DEBUG module initialization calls the selftest. The test initializes replay counter state, submits ordered, duplicate, old, and far-ahead counter values, and verifies whether each should be accepted or rejected by the sliding window.

## Dependencies
It depends on receive-side counter validation behavior, Noise replay-counter definitions, and DEBUG build inclusion.

## Integration Points
- Called from `main.c` in DEBUG builds.
- Directly supports `receive.c` data-packet replay rejection.

## Risks
- If receive-side validation changes, this selftest must be kept aligned or it can either miss regressions or reject valid behavior.
- DEBUG-only execution means production builds rely on separate test coverage.

## Test/Build Signals
- DEBUG module load fails if replay counter expectations fail.
- The most important behavioral signal is rejection of duplicate/too-old encrypted data packets while accepting valid out-of-order packets inside the window.
