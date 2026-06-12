# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_mux_codec.h

## Purpose
This header defines wire-format structures and constants for IOSM MUX Lite and Aggregation codecs, plus the public codec APIs used by MUX and IMEM.

## Important APIs/Data Structures
Important structures include `mux_cmdh`, `mux_acbh`, `mux_adbh`, `mux_adth`, `mux_adgh`, `mux_lite_cmdh`, `ipc_mem_lite_gen_tbl`, and command/header unions. It declares DL decode, command send, flow-control callback, UL trigger/encode/finish/complete helpers, and queue-level update.

## Control Flow
Codec users build commands, decode incoming signatures, aggregate outgoing data, and update queue/credit tables using these structures. Constants define signatures, command IDs, thresholds, buffer sizes, and command timeout.

## Dependencies
It includes `iosm_ipc_mux.h`, inheriting session, MUX, and command parameter definitions. Implementation relies on SKB queues and IMEM timers.

## Integration Points
The header is consumed by MUX lifecycle code, IMEM ops, and MUX codec implementation. It is the framing contract for CP/AP MUX communication.

## Risks
Wire-format structs are firmware-facing. Incorrect signatures, command IDs, alignment assumptions, or threshold changes can cause silent protocol incompatibility.

## Test/Build Signals
Compile signals catch struct/API drift. Runtime validation comes from decoded DL data, command response completion, flow-control ACK exchange, and stable UL throughput in both Lite and Aggregation modes.
