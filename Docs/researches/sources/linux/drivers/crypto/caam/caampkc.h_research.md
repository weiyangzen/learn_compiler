# Research: sources/linux/drivers/crypto/caam/caampkc.h

## Purpose
`caampkc.h` defines the private data structures and descriptor-constructor interface for the CAAM RSA implementation. It describes how RSA keys, per-request state, and request-local descriptors are represented before being turned into hardware job descriptors.

## Important APIs/Data Structures
- `enum caam_priv_key_form`: identifies RSA private-key representations `FORM1`, `FORM2`, and `FORM3`.
- `struct caam_rsa_key`: stores parsed RSA modulus/exponents/CRT members, temp buffers used by CAAM, component lengths, and selected private-key form.
- `struct caam_rsa_ctx`: per-transform container for `caam_rsa_key`, job-ring device pointer, and DMA address for the shared padding buffer.
- `struct caam_rsa_req_ctx`: per-request scratch context containing normalized source scatterlists, input length, edesc pointer, and completion callback.
- `struct rsa_edesc`: software-extended request descriptor with mapped source/destination counts, SEC4 SG table metadata, backlog flag, PDB union, and flexible-array job descriptor storage.
- Descriptor constructor prototypes:
  - `init_rsa_pub_desc()`
  - `init_rsa_priv_f1_desc()`
  - `init_rsa_priv_f2_desc()`
  - `init_rsa_priv_f3_desc()`

## Control Flow
- This header itself is declarative. In execution:
  - key-setup code fills `struct caam_rsa_key` and selects a private-key form;
  - request code fills `struct caam_rsa_req_ctx` and `struct rsa_edesc`;
  - one of the `init_rsa_*_desc()` helpers emits the final hardware job descriptor matching the populated PDB variant.

## Dependencies
- Includes `compat.h` and `pdb.h` for CAAM types and RSA PDB definitions.
- Assumes crypto and DMA-related kernel types are available to users of the header.

## Integration Points
- Directly consumed by `caampkc.c`.
- Couples software request state to low-level CAAM RSA protocol data blocks defined in `pdb.h`.
- Exposes the descriptor-construction API that must match the PDB union embedded in `struct rsa_edesc`.

## Risks
- `struct caam_rsa_key` mixes sensitive key components and temporary arithmetic buffers; lifetime and cleanup discipline in callers is critical.
- `struct rsa_edesc` layout must stay consistent with descriptor builders and SG-table sizing logic in `caampkc.c`.
- The correctness of `FORM2` vs `FORM3` behavior depends on matching length semantics for CRT components and temp buffers declared here.

## Test/Build Signals
- Compile-time mismatches between this header and descriptor/PDB users would fail builds or produce struct-offsetof errors.
- Runtime confidence comes from successful RSA key parsing, descriptor construction, and operation across all three private-key forms.
