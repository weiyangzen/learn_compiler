# Research: sources/linux/drivers/char/tpm/tpm_infineon.c

## Purpose
- Implements the legacy Infineon LPC/MMIO transport for SLD 9630 TT 1.1 and SLB 9635 TT 1.2 devices.
- Talks to the TPM through Infineon-specific register pairs and a vendor framing layer rather than standard TIS FIFO semantics.

## Important APIs and Data Structures
- `struct tpm_inf_dev` stores whether the device is I/O-port or MMIO based plus register offsets and mapped resources.
- `tpm_data_in/out()` and `tpm_config_in/out()` abstract the split data/config register access.
- `tpm_inf_send()` wraps outgoing TPM bytes in the Infineon vendor-layer header.
- `tpm_inf_recv()` parses vendor-layer control packets, including WTX (waiting time extension) messages.
- `tpm_inf_pnp_probe()` discovers resources, validates vendor/product IDs, configures the chip, allocates a TPM chip, and registers it.

## Control Flow
- PnP probe chooses between port and MMIO resources, reserves them, reads chip identification values, configures the I/O base into the device, and enables the data-access register.
- Each send clears FIFOs, sends a vendor-layer header, then sends a data-layer header followed by TPM payload bytes.
- Receive reads a four-byte vendor header first, then either returns data, grants or aborts WTX retries, or reports an error packet.
- Remove and resume both reapply the resource-specific cleanup or configuration steps.

## Dependencies
- Depends on PnP enumeration, optional I/O-port access, MMIO mapping, and the TPM core.
- Does not share TIS helpers because the transport protocol is vendor-specific.

## Integration Points
- Registers as a `pnp_driver` for `IFX0101` and `IFX0102`.
- Reuses generic TPM PM helpers, but wraps resume with chip-specific reconfiguration.
- The TPM core sees this as a standard chip with custom class ops for send/recv/status.

## Risks
- The transport is stateful and proprietary; framing errors, WTX storms, or uncleared FIFOs can desynchronize the command stream.
- Global `tpm_dev` state means only one device instance is realistic.
- Resource handling has multiple branches for port versus MMIO, which widens cleanup and probe-failure surface area.
- Cancellation is effectively unsupported; the file documents WTX abort as the only practical interruption mechanism.

## Test/Build Signals
- Build signal: PnP module registration plus conditional I/O-port support.
- Runtime signal: successful probe logs chip version, vendor ID, product ID, and configured register bases.
- Fault signal: timeouts for `STAT_XFE` or `STAT_RDA`, WTX logs, and vendor-layer error packets are the main observable diagnostics.
