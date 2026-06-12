# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/aux_engine.h

## Purpose
`aux_engine.h` defines the AUX/I2C-over-AUX transaction engine abstraction used for DDC, DPCD, and related display link sideband transactions.

## Important APIs/data structures
Enums define transaction operation (`READ`/`WRITE`), address space (`I2C` or `DPCD`), transaction status values, engine type, and default I2C speeds. `struct i2caux_transaction_payload` describes address space, address, length, and data buffer. `struct i2caux_transaction_request` combines operation, payload, and status.

`union aux_config` contains configuration flags such as allowing AUX when HPD is low. `struct aux_engine` stores instance, DDC object, DC context, function table, delay/retry settings, and acquire-reset state.

`struct read_command_context` and `struct write_command_context` track in-progress AUX command buffers, request/reply packets, retry counters, returned bytes, completion status, and success state.

`struct aux_engine_funcs` provides timeout configuration, lifecycle, engine acquire/release, configuration, raw channel request/reply handling, channel-status query, availability checks, DDC binding, and high-level request submission.

## Control flow
Callers acquire an AUX engine for a DDC object, configure it, submit read/write requests, process replies and retry/defer conditions, then release the engine. Raw channel functions support lower-level AUX transaction implementations.

## Dependencies
The header includes `dc_ddc_types.h`, which supplies DDC objects, AUX request/reply transaction data, default AUX data sizes, and DDC service types. It forward-declares `aux_return_code_type`.

## Integration points
AUX engines are part of resource pools and link initialization flows. They are used by link detection, EDID reads, DPCD access, link training, and HPD-sensitive operations.

## Risks
Retry counters, defer behavior, HPD-low access, and buffer lengths are correctness-sensitive. Misreported status can cause link detection failures or infinite retry-like behavior. The data pointer in payloads must remain valid for transaction duration.

## Test/build signals
Build signals include concrete DCE AUX/I2C engine implementations. Runtime signals include reliable EDID/DPCD reads, link training, handling of NACK/defer/timeout, HPD disconnect behavior, and recovery after engine busy states.
