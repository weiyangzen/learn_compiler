# Research: sources/linux/drivers/char/tpm/tpm_loongson.c

## Purpose
- Implements a thin TPM frontend over the Loongson secure-engine MFD interface.
- Delegates actual command execution and buffering to the `loongson_se_engine` abstraction.

## Important APIs and Data Structures
- `struct tpm_loongson_cmd` describes the command block shared with the secure engine.
- `tpm_loongson_send()` copies the TPM command into the engine buffer, sets the command length, and triggers `loongson_se_send_engine_cmd()`.
- `tpm_loongson_recv()` copies the engine's returned data out of the shared data buffer.
- `tpm_loongson_probe()` initializes the secure-engine TPM channel, programs the command header, allocates a TPM chip, and registers it.

## Control Flow
- Probe asks the parent secure-engine device for `SE_ENGINE_TPM`, seeds `cmd_id` and buffer offset in the shared command block, allocates the TPM chip, marks it TPM 2.0 plus IRQ-backed, and registers it.
- Send validates the request size against the engine buffer and hands execution off to the secure-engine command helper.
- Receive trusts the returned `data_len` in the command result block and copies that many bytes back to the TPM core.

## Dependencies
- Depends on the Loongson secure-engine MFD API from `<linux/mfd/loongson-se.h>`.
- Uses the generic TPM core but no TIS helper layer.

## Integration Points
- Registers as a `platform_driver` named `tpm_loongson`.
- The actual transport boundary is the shared `loongson_se_engine` command/data buffer pair supplied by the parent device.

## Risks
- The file assumes the secure-engine layer handles synchronization, completion, and response validity; this driver adds very little policy of its own.
- It unconditionally sets TPM 2.0 and IRQ flags, so it relies on the parent firmware contract being stable.
- There is no explicit remove path, which is acceptable for a simple platform driver with managed allocations but leaves teardown largely to parent/device core behavior.

## Test/Build Signals
- Build signal: simple `module_platform_driver()` registration with a single probe path.
- Runtime signal: successful probe requires `loongson_se_init_engine()` to return a TPM-capable engine and `tpm_chip_register()` to succeed.
- Integration signal: buffer size enforcement in `send()` is the main direct guard against malformed upper-layer use.
