# Research: sources/linux/drivers/crypto/caam/caampkc.c

## Purpose
`caampkc.c` implements CAAM-backed public-key cryptography for RSA using the Linux `akcipher` API. It parses RSA keys, selects the best private-key representation supported by the provided material, builds RSA job descriptors and PDBs, submits them to CAAM job rings, and completes encrypt/decrypt requests asynchronously.

## Important APIs/Data Structures
- `struct caam_rsa_ctx`: per-transform state with parsed RSA key material, job-ring device handle, and DMA-mapped zero-padding buffer.
- `struct caam_rsa_req_ctx`: per-request context tracking normalized input scatterlists, effective input length, edesc pointer, and chosen completion callback.
- `struct rsa_edesc`: extended descriptor containing mapped SG-table metadata, RSA PDB union, and job descriptor storage.
- RSA PDB builders: `set_rsa_pub_pdb()`, `set_rsa_priv_f1_pdb()`, `set_rsa_priv_f2_pdb()`, `set_rsa_priv_f3_pdb()`.
- Crypto entry points: `caam_rsa_enc()`, `caam_rsa_dec()`, `caam_rsa_set_pub_key()`, `caam_rsa_set_priv_key()`, `caam_rsa_max_size()`, plus tfm init/exit.
- Registration lifecycle: `caam_pkc_init()`, `caam_pkc_exit()`, static algorithm instance `caam_rsa`.

## Control Flow
- `caam_pkc_init()` inspects CAAM hardware registers to determine whether PKHA supports encryption/decryption, allocates a global zero buffer used for left-padding short RSA inputs, and registers the `rsa-caam` engine algorithm.
- Transform init `caam_rsa_init_tfm()` allocates a job ring per tfm, sets request context size, and DMA-maps the shared zero-padding buffer. Exit unmaps padding, frees key material, and releases the job ring.
- Key setup parses ASN.1 RSA keys via `rsa_parse_pub_key()` / `rsa_parse_priv_key()`, strips leading zeros from positive integers, enforces a 4096-bit modulus limit, and tries to build richer private-key forms:
  - FORM1: `(n, d)`
  - FORM2: `(p, q, d)` plus temp buffers
  - FORM3: CRT `(p, q, dP, dQ, qInv)`
- Request execution allocates an edesc, normalizes source data via `rsa_edesc_alloc()` (including optional leading-zero stripping and padding), maps SG tables and key components, fills the appropriate PDB, initializes the job descriptor with `init_rsa_*_desc()`, and submits through `akcipher_enqueue_req()`.
- Completion flows through `rsa_pub_done()` or `rsa_priv_f_done()`, which decode status, unmap key/PDB/input-output DMA objects, free the edesc, and either complete directly or finalize through `crypto_engine` when backlog handling was used.

## Dependencies
- Local CAAM support code: `compat.h`, `regs.h`, `intern.h`, `jr.h`, `error.h`, `desc_constr.h`, `sg_sw_sec4.h`, `caampkc.h`.
- Linux crypto engine and akcipher infrastructure: `<crypto/internal/engine.h>`.
- RSA parsing helpers and ASN.1-derived `struct rsa_key` support from the kernel crypto layer.
- CAAM descriptor initialization functions declared in `caampkc.h` and implemented elsewhere.

## Integration Points
- Registers the `rsa` akcipher implementation as `rsa-caam` via `crypto_engine_register_akcipher()`.
- Integrates with job-ring infrastructure exactly like the non-DPAA2 hash path: a per-transform JR is allocated and requests are enqueued with `caam_jr_enqueue()`.
- Consumes RSA descriptor/PDB definitions from `pdb.h` and CAAM descriptor helpers from the companion header.
- Uses the crypto engine for backlog requests so CAAM queue saturation can be retried cleanly.

## Risks
- RSA request preparation is mapping-heavy and key-form dependent; cleanup paths differ for public key, private FORM1, FORM2, and FORM3, so error-path regressions are easy.
- The implementation only supports modulus lengths up to 4096 bits and explicitly disables registration when PKHA reports “no crypt” capability, limiting functionality on newer partially disabled hardware.
- Leading-zero stripping and zero-padding are semantically important for RSA integers; mistakes here would produce subtle interoperability failures rather than immediate crashes.
- `akcipher_do_one_req()` always calls `rsa_pub_unmap()` on failed immediate enqueue, even though the request might be a private-key operation. That behavior works only if setup has already populated compatible state or the failure path is otherwise safe; it is an area worth scrutiny.

## Test/Build Signals
- Runtime registration signal is the info log reporting PKC algorithms registered in `/proc/crypto`.
- Useful validation covers public encrypt, private decrypt across FORM1/2/3 keys, short-input padding, scatter-gather inputs/outputs, backlog submission through crypto engine, and cleanup on malformed keys or DMA-map failures.
- Build integration depends on `caam_pkc_init()` / `caam_pkc_exit()` being called by the broader CAAM core and on descriptor helper symbols resolving correctly.
