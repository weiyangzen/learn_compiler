# Research: sources/linux/include/linux/tpm_command.h

## Purpose
This header provides legacy TPM 1.2 command/tag constants used by TPM command construction and trusted-key style callers.

## Important APIs/data structures
- Request and response tag constants include `TPM_TAG_RQU_COMMAND`, `TPM_TAG_RQU_AUTH1_COMMAND`, `TPM_TAG_RQU_AUTH2_COMMAND`, `TPM_TAG_RSP_COMMAND`, `TPM_TAG_RSP_AUTH1_COMMAND`, and `TPM_TAG_RSP_AUTH2_COMMAND`.
- Ordinal constants cover `TPM_ORD_GETRANDOM`, `TPM_ORD_OSAP`, `TPM_ORD_OIAP`, `TPM_ORD_SEAL`, and `TPM_ORD_UNSEAL`.
- `SRKHANDLE` and `TPM_NONCE_SIZE` define a common storage-root-key handle and nonce size.

## Control flow
The file contains no executable code. Callers include these symbolic constants when composing TPM 1.2 wire commands and selecting authorization flows.

## Dependencies
There are no local includes; the constants assume surrounding TPM code provides fixed-width integer types and command-buffer helpers.

## Integration points
It integrates with TPM 1.2 command builders, seal/unseal logic, OSAP/OIAP authorization setup, and random-number command paths.

## Risks
These are raw wire constants, so a wrong tag or ordinal produces TPM command failure or misinterpreted authorization state. The header does not distinguish TPM 1.2 and TPM 2.0 at type level, so mixed use must be guarded by caller logic.

## Test/build signals
Compile signals are simple inclusion by TPM users. Runtime validation comes from successful TPM 1.2 random, seal, unseal, and authorization commands using buffers built from these constants.
