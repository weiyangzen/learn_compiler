# Research: sources/linux/drivers/char/tpm/tpm_svsm.c

## Purpose
- Implements the AMD SVSM vTPM frontend used by SEV-SNP guests.
- Sends TPM commands through the SVSM vTPM protocol using a physically contiguous per-device buffer.

## Important APIs and Data Structures
- `struct tpm_svsm_priv` stores the single internal command/response buffer.
- `tpm_svsm_send()` fills an SVSM request header around the TPM bytes, sends it through `snp_svsm_vtpm_send_command()`, and parses the response back into the caller buffer.
- `tpm_svsm_probe()` allocates the internal buffer, allocates the TPM chip, forces synchronous operation, probes TPM 2.0 capability, and registers the chip.

## Control Flow
- Probe allocates the private structure and one page of memory because the SVSM protocol caps the shared buffer to one page.
- The driver allocates a TPM chip, marks it synchronous, runs `tpm2_probe()` before registration, then registers the chip.
- Every command uses the same internal physically contiguous buffer because the SVSM wire format prepends its own header before the TPM bytes.
- Remove simply unregisters the chip.

## Dependencies
- Depends on the SVSM TPM helpers from `<linux/tpm_svsm.h>` and SEV/SNP support from `<asm/sev.h>`.
- Uses the generic TPM core for probe and registration but no bus transport layer.

## Integration Points
- Registers as a `platform_driver` named `tpm-svsm` using `module_platform_driver_probe()`.
- Integrates with the SVSM guest/firmware boundary rather than with I2C/SPI/MMIO hardware.

## Risks
- The internal buffer size is fixed to one page by the SVSM ABI, so oversized requests or future ABI growth would require driver changes.
- The file assumes the SVSM helper APIs handle low-level validation and guest-to-SVSM calling conventions correctly.
- The driver probes TPM 2.0 explicitly; failure there prevents registration entirely.

## Test/Build Signals
- Build signal: platform-driver probe registration and explicit dependency on SVSM headers.
- Runtime signal: successful probe logs whether the discovered SVSM vTPM is 2.0 or 1.2, though the code expects TPM 2.0 probing.
- Fault signal: failures in request fill, SVSM call, response parse, or `tpm2_probe()` stop the device before registration.
