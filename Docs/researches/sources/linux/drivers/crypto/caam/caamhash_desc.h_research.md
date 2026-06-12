# Research: sources/linux/drivers/crypto/caam/caamhash_desc.h

## Purpose
`caamhash_desc.h` is the small public header for CAAM hash shared-descriptor support. It publishes descriptor size constants, the XCBC algorithm classifier, and prototypes for the two shared-descriptor constructor functions.

## Important APIs/Data Structures
- Descriptor length macros: `DESC_AHASH_BASE`, `DESC_AHASH_UPDATE_LEN`, `DESC_AHASH_UPDATE_FIRST_LEN`, `DESC_AHASH_FINAL_LEN`, `DESC_AHASH_DIGEST_LEN`.
- `static inline bool is_xcbc_aes(u32 algtype)`: helper that recognizes AES-XCBC based on CAAM algorithm selector bits.
- Function prototypes:
  - `cnstr_shdsc_ahash(...)`
  - `cnstr_shdsc_sk_hash(...)`

## Control Flow
- No runtime control flow is implemented here. The header supplies constants and signatures that drive descriptor sizing, buffer allocation, and algorithm-family branching in the CAAM hash drivers.

## Dependencies
- Assumes visibility of CAAM command-size macros, algorithm bit masks, `u32`, `bool`, and `struct alginfo` from surrounding CAAM headers.
- Included by descriptor-construction code and both job-ring and DPAA2 hash implementations.

## Integration Points
- Used by `caamhash.c` and `caamalg_qi2.c` to size shared-descriptor storage and call the shared constructor helpers.
- Used by `caamhash_desc.c` to define its exported interface and shared helper classification.

## Risks
- The descriptor-size macros are coupled to the command sequence emitted by `caamhash_desc.c`; if constructor logic grows without updating these constants, callers may under-allocate descriptor space.
- `is_xcbc_aes()` is a low-level bitmask helper, so any upstream change to CAAM algorithm encoding would need to be reflected here or downstream branching will be wrong.

## Test/Build Signals
- Build issues would surface as compile failures or buffer sizing problems in callers.
- Runtime validation is indirect: correct operation of ahash/XCBC descriptor allocation and algorithm registration depends on these macros and prototypes matching implementation reality.
