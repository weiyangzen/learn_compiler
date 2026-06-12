# Research: sources/linux/drivers/crypto/caam/pkc_desc.c

## Purpose
This file builds CAAM RSA public and private job descriptors for the public-key accelerator path. It handles the three supported private-key forms plus the public-key form.

## Important APIs/Data Structures
- `init_rsa_pub_desc()`
- `init_rsa_priv_f1_desc()`
- `init_rsa_priv_f2_desc()`
- `init_rsa_priv_f3_desc()`
- Consumes RSA PDB structs declared in `pdb.h` via `caampkc.h`.

## Control Flow
Each function initializes a job descriptor with the correct PDB length, appends the scatter/gather flags and DMA pointers in the order required by the hardware, adds any trailing length word, and appends a final RSA protocol operation command selecting public encrypt or private decrypt plus the appropriate private-key form.

## Dependencies
- `desc_constr.h` for descriptor append helpers.
- `caampkc.h` for RSA PDB type visibility and related PKC declarations.

## Integration Points
- Used by CAAM public-key algorithm implementations to turn populated RSA PDBs into executable job descriptors.
- Relies on `pdb.h` size macros matching the exact number of appended words.

## Risks
- There is no validation of pointer presence, buffer size, or RSA form correctness here; callers must prepare valid PDBs.
- The file assumes the hardware-specific pointer order exactly matches the PDB semantics for each RSA form.

## Test/Build Signals
- No standalone tests or logging.
- Validation happens indirectly when PKC callers execute the generated descriptors successfully.
