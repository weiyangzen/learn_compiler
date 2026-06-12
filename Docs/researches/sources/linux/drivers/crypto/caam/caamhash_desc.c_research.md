# Research: sources/linux/drivers/crypto/caam/caamhash_desc.c

## Purpose
`caamhash_desc.c` centralizes construction of reusable CAAM shared descriptors for hash operations. It encapsulates the descriptor-encoding rules for standard ahash/HMAC flows and AES-XCBC/CMAC-style keyed hashes so callers can build transform descriptors without duplicating low-level command sequences.

## Important APIs/Data Structures
- `cnstr_shdsc_ahash()`: constructs a shared descriptor for class-2 hash/HMAC operations, with optional key loading and optional import of a prior context register.
- `cnstr_shdsc_sk_hash()`: constructs a shared descriptor for class-1 symmetric-key-hash operations such as AES-XCBC and CMAC.
- `is_xcbc_aes()` from the companion header is used to select XCBC-specific save/restore behavior.
- Inputs are descriptor buffers (`u32 *desc`) plus `struct alginfo *adata`, algorithm state flags, digest/context sizes, and SEC era.

## Control Flow
- `cnstr_shdsc_ahash()` initializes a serial shared descriptor, conditionally emits key-loading commands for keyed modes except plain update, optionally imports saved context, emits the class-2 operation command, then appends FIFO load/store instructions to consume message bytes and export either digest or intermediate context.
- For SEC era < 6 it inlines split keys with `append_key_as_imm`; for later eras it uses `append_proto_dkp`, changing how HMAC key material is represented.
- `cnstr_shdsc_sk_hash()` initializes a descriptor with `HDR_SAVECTX`, adds a jump that skips repeated key/context setup once shared, distinguishes INIT/INITFINAL from UPDATE/FINALIZE, restores saved context for later operations, runs the class-1 operation, stores resulting context, and for XCBC INIT saves K1 explicitly.

## Dependencies
- Descriptor construction helpers from `desc_constr.h`.
- `struct alginfo` semantics supplied by broader CAAM code.
- Algorithm and load/store opcode constants from included CAAM headers via `compat.h` and `caamhash_desc.h`.

## Integration Points
- Consumed by both `caamhash.c` and the DPAA2 path inside `caamalg_qi2.c` to populate transform-level shared descriptors.
- Exported with `EXPORT_SYMBOL`, so it is intended as shared support logic rather than file-local implementation detail.
- Its emitted descriptor shape determines the correctness of update/final/digest request builders elsewhere.

## Risks
- Descriptor encoding is extremely sensitive to state flags and context sizes; a small change can break all higher-level hash flows.
- Era-dependent key-loading behavior means callers must provide coherent `alginfo` fields (`keylen`, `keylen_pad`, `key_dma`, `key_virt`, `key_inline`).
- XCBC and CMAC differ in whether key/context are restored from memory or immediate data; mixing those rules would corrupt authentication output.

## Test/Build Signals
- Builds as a support module and exports the constructor symbols.
- Practical validation comes from higher-level hash algorithm tests covering first/update/final/digest flows for HMAC, XCBC, and CMAC on multiple SEC eras.
