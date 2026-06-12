# Research: sources/linux/drivers/crypto/atmel-i2c.h

## Purpose
Defines the wire-format structures, protocol constants, per-client private state, work-item structure, and exported helper prototypes for the Atmel secure-element I2C transport layer.

## Important APIs/Data Structures
- Protocol constants for word address, wake/sleep tokens, response sizes, command opcodes, zone selectors, execution times, and OTP/configuration offsets.
- `struct atmel_i2c_cmd`: packed command/response container containing header fields, inline payload buffer, execution delay, and expected response size.
- `struct atmel_ecc_driver_data`: global list and lock used by the ECC driver to distribute transforms across clients.
- `struct atmel_i2c_client_priv`: per-client transport state with mutex, computed wake token, active-transform counter, and hardware RNG handle.
- `struct atmel_i2c_work_data`: async transport work item containing context, callback, optional request pointer, `work_struct`, and embedded command.
- Exported helper prototypes for probe, queueing, synchronous send/receive, and command initialization helpers.

## Control Flow
The header itself has no runtime flow. It defines the shared packet and state layouts that `atmel-i2c.c`, `atmel-ecc.c`, and `atmel-sha204a.c` populate and pass between synchronous or asynchronous I2C command paths.

## Dependencies
- Kernel types and `struct hwrng`.
- Included by the transport implementation and both secure-element client drivers in this subset.

## Integration Points
- Centralizes the secure-element protocol contract so all users construct packets and interpret responses consistently.
- Bridges transport concerns (`atmel_i2c_client_priv`, `atmel_i2c_work_data`) with higher-level crypto consumers such as ECDH and RNG/OTP access.

## Risks
- Packet field sizes and offsets are protocol-critical; changes here would immediately affect CRC coverage, response parsing, and public-key/shared-secret sizing.
- The active-transform counter and RNG reuse the same client-private structure, so concurrency assumptions are shared across unrelated consumers.

## Test/Build Signals
- Compile-time signals include consistent structure sizing and successful symbol references from consumer drivers.
- Runtime validation is indirect through successful I2C transactions, correct command lengths, and proper async callback behavior.
