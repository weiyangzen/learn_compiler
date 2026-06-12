# Research: sources/linux/drivers/crypto/caam/pdb.h

## Purpose
This header defines CAAM Protocol Data Block layouts for protocol acceleration and public-key operations. It models the exact memory layout expected by hardware for IPsec, WiFi, WiMAX, MACsec, TLS/DTLS, SRTP, DSA/ECDSA, and RSA descriptors.

## Important APIs/Data Structures
- Protocol option macros for IPsec, WiFi, WiMAX, MACsec, TLS, SRTP, DSA, and RSA.
- PDB structs such as `struct ipsec_encap_pdb`, `struct ipsec_decap_pdb`, `struct wifi_encap_pdb`, `struct tls_block_encap_pdb`, `struct srtp_decap_pdb`, `struct dsa_sign_pdb`, and RSA PDB forms `rsa_pub_pdb`, `rsa_priv_f1_pdb`, `rsa_priv_f2_pdb`, `rsa_priv_f3_pdb`.
- Size helpers like `SIZEOF_RSA_PUB_PDB` and the private-key form size macros.

## Control Flow
There is no runtime logic. Higher-level descriptor builders populate these structs in CPU memory, then descriptor helpers in `desc_constr.h` and algorithm-specific code point the hardware at them or inline their lengths into job descriptors.

## Dependencies
- Uses generic kernel integer types and `dma_addr_t` from `compat.h`.

## Integration Points
- Consumed directly by `pkc_desc.c` for RSA descriptor construction.
- Also provides protocol block definitions for many CAAM protocol accelerators outside this subset.

## Risks
- Layout fidelity is critical; these structs are effectively a hardware ABI.
- Some members represent DECO writeback regions, so callers must understand which fields CAAM mutates in place.

## Test/Build Signals
- No direct tests.
- Correctness is inferred through successful protocol/public-key descriptor execution.
