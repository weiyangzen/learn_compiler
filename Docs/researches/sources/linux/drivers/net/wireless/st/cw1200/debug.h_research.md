# Research: sources/linux/drivers/net/wireless/st/cw1200/debug.h

## Purpose
This header defines CW1200 debugfs state and lightweight counter helpers used by datapath code.

## Important APIs/data structures
`struct cw1200_debug_priv` stores the debugfs directory pointer and counters for TX, aggregated TX, RX, aggregated RX, multi-TX, cache misses, alignment events, TTL drops, TX bursts, and block-ack statistics. Public functions are `cw1200_debug_init` and `cw1200_debug_release`. Inline helpers increment or assign individual counters.

## Control flow
Most inline helpers assume `priv->debug` is valid and directly update counters. `cw1200_debug_ba` stores current BA counters as a snapshot. Initialization and release are implemented in `debug.c`.

## Dependencies
The header references `struct dentry` and `struct cw1200_common` through included users. The actual debugfs dependency is in `debug.c`; this header mainly exposes the shared private structure.

## Integration points
TX/RX, queue, and BH code use the inline helpers to record diagnostic events. The debugfs `status` file reads the accumulated values. `main.c` owns lifecycle by calling init/release around mac80211 registration.

## Risks
Counters are plain integers with no atomic protection, so they are best-effort diagnostics under concurrent datapath updates. Callers must not invoke helpers before `cw1200_debug_init` succeeds or after release clears `priv->debug`.

## Test/build signals
Compilation verifies helper names and struct fields. Runtime signals are nonzero counters in debugfs after traffic, no NULL dereferences during early probe failure or teardown, and stable debugfs removal.
