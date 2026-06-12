# Research: sources/linux/include/linux/mfd/loongson-se.h

## Purpose
This header defines the Loongson Security Engine MFD command/interrupt register map, engine IDs, command sizes, engine state, and command helper APIs.

## Important APIs/Data Structures
Constants define command timeout, send-command register and length, generic command opcodes, secure-engine interrupt status/enable/clear/set registers, interrupt masks, engine IDs for RNG and TPM, engine command bases, and fixed command buffer size. `struct loongson_se_engine` stores device, engine ID, MMIO base, command buffer, and command length/state needed for a transaction. APIs include `loongson_se_init_engine` and `loongson_se_send_engine_cmd`.

## Control Flow
Consumers initialize an engine by ID, fill the command buffer for a specific engine command, send it through the shared command register, and wait for completion/interrupt or timeout.

## Dependencies
It depends on device and MMIO types from including code and uses `BIT()` for interrupt masks.

## Integration Points
Loongson RNG, TPM, and other security-engine child drivers use the same engine abstraction and command transport. The MFD parent provides the MMIO base and interrupt handling around these registers.

## Risks
Command buffers are fixed at 32 bytes, so length validation is mandatory. Engine IDs and command bases must match; sending a TPM command to the RNG engine, for example, would fail or produce undefined hardware behavior. Timeout handling must clear or recover interrupt state before retry.

## Test/Build Signals
Build signal is compilation of Loongson SE core and child drivers. Runtime signals include engine initialization, successful RNG/TPM commands, interrupt completion, timeout error reporting, and no stale interrupt bits after failures.
