# Research: sources/linux/drivers/hwtracing/stm/p_basic.c

## Purpose
This file implements the basic STM framing protocol. It writes payload bytes as STP data packets and terminates successful frames with a FLAG packet.

## Important APIs/data structures
The core object is `basic_pdrv`, a `struct stm_protocol_driver` named `p_basic`. Its only protocol callback is `basic_write()`.

## Control flow
Module init registers the protocol with STM core. `basic_write()` resolves the output master and channel, calls `stm_data_write()` with timestamp on the first packet, and emits a non-timestamped FLAG packet when data was written. Module exit unregisters the protocol.

## Dependencies
The file depends on STM protocol registration and `stm_data_write()` from the STM core, plus STP packet constants from `<linux/stm.h>`.

## Integration points
Policy creation without a protocol suffix falls back to `p_basic` when available. STM char writes and source writes use this protocol after policy output assignment.

## Risks
The protocol carries minimal metadata, so receiver-side correlation is limited compared with SyS-T. FLAG emission is skipped on zero or negative data writes.

## Test/build signals
Build requires STM core symbols. Runtime signals include `p_basic` protocol lookup success, policy nodes using it, successful writes producing data packets followed by FLAG packets, and clean unregister.
