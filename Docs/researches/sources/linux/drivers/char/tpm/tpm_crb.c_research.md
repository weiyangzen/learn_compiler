# Research: sources/linux/drivers/char/tpm/tpm_crb.c
## Purpose
This file implements the TPM2 Command Response Buffer backend defined by the TCG CRB specification. It supports multiple ACPI start methods, including direct CRB start, ACPI start methods, ARM SMC, Arm FF-A, and Microsoft Pluton doorbell-based variants.

## Important APIs/Data Structures
- `struct crb_priv` stores start-method metadata, mapped CRB registers, command/response buffers, Pluton doorbell addresses, and FF-A/SMC details.
- `crb_cmd_ready()`, `crb_go_idle()`, `crb_request_locality()`, and `crb_relinquish_locality()` implement locality and command-state transitions.
- `crb_send()` and `crb_recv()` are the core transport operations exposed in `tpm_crb`.
- `crb_map_io()` parses ACPI-described resources and maps the CRB registers and command/response buffers.
- `crb_acpi_probe()` is the platform-driver entry point that builds the TPM2 chip around the mapped CRB backend.

## Control Flow
Probe reads the ACPI `TPM2` table, validates the start method, extracts any extra SMC/FF-A/Pluton parameters, maps the CRB register block and command/response buffers, allocates a `tpm_chip`, marks it TPM2, bootstraps it, applies an AMD hwrng quirk if needed, and registers the chip. Runtime command flow uses backend ops: command-ready and locality helpers transition the CRB registers into an executable state, `crb_send()` writes the outgoing command to the mapped buffer and invokes the correct start mechanism, and `crb_recv()` copies back the TPM response after completion. Cancellation writes the CRB cancel bit and may invoke firmware-specific start paths to deliver it.

## Dependencies
- ACPI, platform-device, memory-mapping, and PM infrastructure.
- Optional ARM SMC support, optional FF-A support via `tpm_crb_ffa.h`, and optional Pluton-specific doorbell registers.
- Generic TPM core registration, startup, PM, and hwrng integration from `tpm.h`.

## Integration Points
- A major TPM2 hardware backend for the generic TPM subsystem, ending in `tpm_chip_register()`.
- Uses ACPI `MSFT0101` identification and the global `TPM2` ACPI table.
- Integrates with generic TPM2 command handling, sysfs, eventlog, hwrng, and userspace char devices after registration.

## Risks
- The file contains numerous firmware and platform quirks; incorrect start-method handling can leave the TPM inaccessible even when the ACPI table is present.
- Resource mapping is subtle because firmware may describe overlapping or inconsistent command/response windows; the code includes fixups but also warns that some systems are broken.
- Pluton, FF-A, and SMC paths each add transport-specific failure modes beyond plain CRB register access.

## Test/Build Signals
- Built only when `CONFIG_TCG_CRB` is enabled; FF-A-specific behavior additionally depends on `CONFIG_TCG_ARM_CRB_FFA`.
- Successful probe requires a valid ACPI `TPM2` table, correct resource mapping, and successful `tpm_chip_bootstrap()`.
- Runtime signals include `cmdReady timed out`, `goIdle timed out`, ACPI resource warnings, and start-method specific firmware bug logs.
