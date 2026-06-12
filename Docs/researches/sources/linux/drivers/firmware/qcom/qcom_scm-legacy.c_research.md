# Research: sources/linux/drivers/firmware/qcom/qcom_scm-legacy.c

## Purpose
This file implements the legacy Qualcomm SCM calling convention. It builds command and response buffers in memory for normal calls and uses register-only SMC encodings for atomic calls, supporting older Qualcomm firmware that predates the Arm SMCCC-style SCM interface.

## Important APIs/Data Structures
The internal wire structures are `struct scm_legacy_command`, `struct scm_legacy_response`, and a local `struct arm_smccc_args`. The exported internal entry points are `scm_legacy_call()` and `scm_legacy_call_atomic()`. Helper routines compute command, response header, and response buffer addresses from offsets stored in little-endian firmware structures.

## Control Flow
`scm_legacy_call()` allocates a page-aligned command/response buffer, fills command metadata and arguments, DMA maps it, and invokes SMC function class 1 with a context ID pointer and the command physical address. It serializes calls with `qcom_scm_lock`, retries internally only for `QCOM_SCM_INTERRUPTED`, then polls the response header until `is_complete` is set. Response words are copied into `struct qcom_scm_res` if requested.

`scm_legacy_call_atomic()` asserts that the argument count fits in five registers, encodes service, command, class, IRQ mask, and argument count into the SMC function ID, performs a direct `arm_smccc_smc()`, and returns register results without DMA buffer setup.

## Dependencies
The file depends on Arm SMCCC SMC helpers, DMA mapping, little-endian conversions, mutex serialization, and shared SCM descriptors/constants from `qcom_scm.h`.

## Integration Points
`qcom_scm.c` selects this transport at runtime when convention probing falls back to `SMC_CONVENTION_LEGACY`. The legacy file is linked into `qcom-scm.o` with the modern SMC transport, so callers use the same high-level exported SCM APIs regardless of firmware convention.

## Risks
The normal path busy-waits on `rsp->is_complete` after the SMC returns; broken firmware can hang the caller. Cache maintenance is handled only for the command/response envelope, while callers remain responsible for any other shared buffers. Atomic calls use `BUG_ON()` for oversized argument lists and return raw `a0`, unlike the normal path's remapped errors.

## Test/Build Signals
Build coverage is automatic when `CONFIG_QCOM_SCM` is enabled. Runtime coverage requires hardware or emulation that probes as legacy SCM. Useful signals are successful boot-address setup, IO read/write, and PAS operations on older Qualcomm SoCs, plus absence of DMA mapping failures and response polling hangs.
