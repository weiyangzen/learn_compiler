# Research: sources/linux/include/soc/fsl/caam-blob.h

## Purpose
Declares the NXP CAAM blob generation interface for encapsulating and decapsulating secure blobs and protected keys. It describes required buffer sizes, overheads, key modifiers, and helper validation for blob operations.

## Important APIs/Data Structures
Constants define key modifier length, blob overhead, maximum length, CCM/ECB algorithm IDs, nonce/ICV sizes, and protected-key header size. `struct caam_pkey_info` stores protected-key metadata and flexible key bytes. `struct caam_blob_info` carries input/output DMAable buffers, lengths, key modifier, modifier length, and protected-key information. APIs include `caam_blob_gen_init()`, `caam_blob_gen_exit()`, `caam_process_blob()`, and inline wrappers `caam_encap_blob()` and `caam_decap_blob()`.

## Control Flow
A caller initializes a CAAM blob context, fills `caam_blob_info` with DMAable input/output buffers and a key modifier, then calls encapsulation or decapsulation. Inline wrappers first validate minimum output/input length against `CAAM_BLOB_OVERHEAD`, then dispatch to `caam_process_blob()` with the operation direction. Exit releases job-ring/blob resources.

## Dependencies
Includes `<linux/types.h>` and `<linux/errno.h>`, and relies on CAAM hardware/job-ring support implemented elsewhere. Boolean parameters and flexible arrays require normal Linux C environment support.

## Integration Points
Used by security, key management, or storage code that needs CAAM hardware-backed blob wrapping. It integrates with CAAM job rings and protected-key formats while keeping the hardware details behind an opaque `caam_blob_priv`.

## Risks
Input and output buffers must be DMAable and correctly sized. `key_mod_len` must not exceed `CAAM_BLOB_KEYMOD_LENGTH`; callers must enforce or expect implementation errors. Decapsulation rejects blobs smaller than overhead, and protected-key flexible arrays require careful allocation sizing.

## Test/Build Signals
Build signals include CAAM blob users compiling. Runtime signals include `caam_blob_gen_init()` returning a valid context on supported hardware or `ERR_PTR(-ENODEV)` otherwise, successful encapsulation/decapsulation length updates, and `-EINVAL` from inline validation for undersized buffers.
