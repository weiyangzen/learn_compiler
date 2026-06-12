# Research: sources/linux/drivers/tee/tstee/tstee_private.h

## Purpose

This private header defines the Trusted Services RPC protocol constants and the small driver-private state structures used by the Arm TSTEE driver.

## Important APIs/data structures

- `TS_RPC_UUID` identifies the FF-A device implementing the Trusted Services RPC protocol.
- `TS_RPC_PROTOCOL_VERSION` is the protocol version accepted by the driver.
- `TS_RPC_CTRL_*` macros pack and unpack the RPC control register fields, status bits, interface ID, and opcode.
- `TS_RPC_OP_*` constants define management operations for version, memory retrieve, memory relinquish, and service info.
- `TS_RPC_SERVICE_*` constants define service invocation argument/result registers.
- `struct tstee`, `struct ts_session`, and `struct ts_context_data` hold driver, session, and per-context state.

## Control flow

The header has no standalone runtime flow. `core.c` uses the packing macros to build FF-A direct-message register arrays and uses the index constants to interpret response registers.

## Dependencies

It depends on FF-A, bitops/bitfield helpers, TEE core types, UUID definitions, xarray, and fixed-width integer types.

## Integration points

`core.c` includes this header for all protocol constants and private structs. The FF-A device ID table uses `TS_RPC_UUID`, and all direct-message calls use the register indexes and packing macros from this file.

## Risks

The constants encode an external Trusted Services ABI. Any drift from the secure partition implementation will break probe, memory sharing, or service invocation. The protocol uses only five direct-message registers in the current implementation; adding features may require careful extension of register indexing.

## Test/build signals

Compile-time coverage comes from building `core.c`. Runtime signals include successful protocol version response, correct service info lookup by UUID, valid retrieve/relinquish memory RPC status, and service invoke responses with expected status and response length.
