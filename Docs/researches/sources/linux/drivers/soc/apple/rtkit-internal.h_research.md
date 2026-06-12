# Research: sources/linux/drivers/soc/apple/rtkit-internal.h

## Purpose
Defines private RTKit library state shared between the protocol core and crashlog parser.

## Important APIs/data structures
Defines endpoint constants and `struct apple_rtkit`, which stores client cookie/ops, device, mailbox, completions, protocol version, power states, crash flag, endpoint bitmap, shared-memory buffers, syslog metadata, and ordered workqueue. Declares `apple_rtkit_crashlog_dump()`.

## Control flow
The header describes the persistent state used by RTKit boot, endpoint discovery, power-state acknowledgements, mailbox RX work dispatch, buffer setup, crash handling, and shutdown/reinit paths.

## Dependencies
Depends on bitmap, completion, DMA mapping, workqueue, public `linux/soc/apple/rtkit.h`, and local `mailbox.h`.

## Integration points
Included by `rtkit.c` and `rtkit-crashlog.c`. Client drivers see only the public RTKit header, while this internal header preserves the in-directory implementation contract.

## Risks
State fields are touched by mailbox IRQ context, ordered workqueue context, and client calls. Any layout or locking change must preserve those concurrency assumptions. The include guard contains a typo in `INTERAL`, but it is consistent and functional.

## Test/build signals
Compile/link of `apple-rtkit.o` validates declarations. Runtime RTKit boot, crashlog, and power-management tests exercise the state described here.
