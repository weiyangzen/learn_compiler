# Research: sources/linux/include/linux/psp-tee.h

## Purpose
Declares the AMD PSP Trusted Execution Environment interface for loading trusted applications, managing sessions, invoking commands, and mapping shared memory.

## Important APIs/Data Structures
`enum tee_cmd_id` lists TEE command IDs. The exported APIs are `psp_tee_process_cmd()` and `psp_check_tee_status()`.

## Control Flow
With `CONFIG_CRYPTO_DEV_SP_PSP`, callers submit a command buffer and wait for a TEE response status. Without PSP support, both APIs return `-ENODEV`.

## Dependencies
Includes kernel types and errno definitions.

## Integration Points
The AMD TEE driver and PSP/CCP implementation use this as their command boundary.

## Risks
Command buffer length and layout are trusted-OS ABI details outside this header. Callers must distinguish Linux return errors from TEE command status.

## Test/Build Signals
Build both PSP-enabled and disabled configurations; runtime TEE availability and command timeout/error tests validate integration.
