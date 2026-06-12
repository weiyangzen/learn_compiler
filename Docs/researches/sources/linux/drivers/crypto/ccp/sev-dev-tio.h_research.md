# Research: sources/linux/drivers/crypto/ccp/sev-dev-tio.h

## Purpose
Declares the public SEV-TIO state structures and command entrypoints shared between the low-level TIO firmware transport and the PCI TSM integration layer.

## Important APIs/Data Structures
- `struct sla_addr_t` is the firmware-facing encoded address type used throughout TIO command buffers.
- `struct tsm_spdm` stores in-flight DOE/SPDM request and response buffers.
- `struct tsm_dsm_tio` is the main per-device SEV-TIO state: device-context and SPDM-related SLA buffers, mapped request/response headers, last command/PSP return, a small command snapshot buffer, one auxiliary data page, and up to eight IDE stream pointers.
- `struct tio_dsm` embeds `struct pci_tsm_pf0`, `struct tsm_dsm_tio`, and a backpointer to `struct sev_device`.
- `struct sev_tio_status` mirrors the firmware-reported capability/status page for TIO enablement and buffer sizing.

## Control Flow
- The header makes the split layering explicit: `sev-dev-tsm.c` owns PCI/TSM policy and uses `sev_tio_*()` functions declared here to drive firmware operations implemented in `sev-dev-tio.c`.

## Dependencies
- Includes PCI TSM, PCI IDE, generic TSM, and SEV UAPI headers.
- Exposes `struct sev_device` transitively through `struct tio_dsm`, tying TIO support to the broader SEV driver.

## Integration Points
- Shared directly by `sev-dev-tio.c`, `sev-dev-tsm.c`, and SEV core code that wants command-buffer sizing.
- The `TIO_IDE_MAX_TC` constant and `ide[]` array show that transport-class setup is coordinated with PCI IDE stream management.

## Risks
- Several structures are packed and reflect firmware contracts; field drift would break transport compatibility.
- `SEV_TIO_MAX_COMMAND_LENGTH` constrains the saved command image used during SPDM continuation, so adding larger TIO commands would require coordinated changes.

## Test/Build Signals
- The presence of explicit min/max sizes in `struct sev_tio_status` indicates that runtime tests should validate negotiated buffer sizes rather than relying on compile-time constants.
- Compile-time coupling to PCI TSM and IDE headers is a signal that this functionality is configuration-sensitive.
