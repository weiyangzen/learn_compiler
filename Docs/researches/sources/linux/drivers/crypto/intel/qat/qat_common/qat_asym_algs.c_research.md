# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_asym_algs.c

## Purpose
Implements QAT-backed Linux crypto support for RSA and Diffie-Hellman, including key import, flat-parameter-table construction, DMA mapping, fallback handling, completion callbacks, and algorithm registration.

## Important APIs/data structures
Key contexts are `struct qat_rsa_ctx` and `struct qat_dh_ctx`; per-request state is `struct qat_asym_request` with embedded RSA or DH input/output parameter blocks. Important routines include `qat_rsa_enc()`, `qat_rsa_dec()`, `qat_rsa_setpubkey()`, `qat_rsa_setprivkey()`, `qat_dh_set_secret()`, `qat_dh_generate_public_key()`, `qat_dh_compute_shared_secret()`, `qat_alg_asym_callback()`, and registration helpers `qat_asym_algs_register()`/`qat_asym_algs_unregister()`.

## Control flow
At transform initialization the code selects a QAT instance and, for DH, allocates a software fallback transform. Key setup imports or decodes user material, normalizes leading zeros, and stores aligned DMA-coherent modulus/exponent or DH parameter buffers. Request submission builds a `struct icp_qat_fw_pke_request`, chooses a firmware function ID from key size and mode, DMA-maps aligned input/output buffers plus the flat parameter table, sets the opaque pointer to the request object, and sends through the shared backlog-aware send path. Completion callbacks decode PKE status, unmap all DMA objects, copy aligned output buffers back into scatterlists if needed, and complete the Linux crypto request.

## Dependencies
Depends on Linux akcipher and kpp APIs, RSA/DH parsers, DMA mapping, scatterwalk helpers, the PKE firmware protocol in `icp_qat_fw_pke.h`, QAT instance management, and shared submission logic in `qat_algs_send.c`.

## Integration points
This file is the asymmetric counterpart to `qat_algs.c`, bridging the Linux crypto API to the PKE transport ring. It uses the same backlog model and QAT instance infrastructure as the symmetric and compression code.

## Risks
The flat-table PKE interface is sensitive to parameter ordering and exact key sizes. RSA private-key setup supports CRT optimization when parameters are present, which improves performance but adds more secret buffers and cleanup paths. DH falls back when modulus sizes are outside the supported fixed set, so behavior varies by parameter size. DMA cleanup paths are complex and therefore regression-prone.

## Test/build signals
Build signals are successful `rsa` and `dh` registration with the crypto API. Runtime signals include correct max-size reporting, successful key import, proper fallback for unsupported DH sizes, and valid RSA/DH round-trip operations without leaked DMA mappings.
