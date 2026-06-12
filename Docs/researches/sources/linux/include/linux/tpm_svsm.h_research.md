# Research: sources/linux/include/linux/tpm_svsm.h

## Purpose
This header defines request and response objects for an SVSM-backed virtual TPM command channel and inline helpers for filling command buffers.

## Important APIs/data structures
- `SVSM_VTPM_MAX_BUFFER` sets the maximum payload size for virtual TPM exchanges.
- `struct svsm_vtpm_request` and `struct svsm_vtpm_response` carry generic request/response metadata and buffers.
- `struct svsm_vtpm_cmd_request` and `struct svsm_vtpm_cmd_response` specialize those layouts for TPM command transport.
- Inline helpers copy caller buffers into requests and copy response buffers back to callers.

## Control flow
A caller prepares an SVSM vTPM command request, copies the TPM command bytes into the fixed buffer, submits it to the SVSM transport outside this header, then copies the returned bytes from the response if the reported response size fits the destination.

## Dependencies
The header includes errno, string, and type definitions. It depends on an external SVSM invocation layer to actually deliver the vTPM command.

## Integration points
It integrates with confidential-computing guests that expose TPM semantics through an SVSM service instead of a physical TPM bus driver.

## Risks
The fixed maximum buffer is a hard ABI constraint. Callers must validate lengths before copying and must treat response sizes as untrusted. Because this is a virtualized security device path, failure handling and transport authentication are security-sensitive.

## Test/build signals
Build signals include successful inclusion by SVSM vTPM code. Runtime signals include bounded request copies, valid TPM command/response round trips, rejection of oversize payloads, and correct error propagation from the SVSM layer.
