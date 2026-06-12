# Research: sources/linux/drivers/crypto/caam/caamalg_desc.c

## Purpose

This file is the CAAM descriptor construction layer for the Linux CAAM crypto drivers. It translates higher-level algorithm configuration in `struct alginfo` plus mode-specific parameters into CAAM shared descriptors and job descriptors. The generated descriptors cover AEAD, GCM, RFC4106, RFC4543, ChaCha20-Poly1305, generic skcipher, XTS skcipher, and protected-blob decapsulation paths. The file exists so runtime request code can reuse prebuilt descriptor templates instead of rebuilding hardware instruction streams for every request.

## Important APIs And Data Structures

- Exported descriptor builders:
  - `cnstr_shdsc_aead_null_encap()` / `cnstr_shdsc_aead_null_decap()`
  - `cnstr_shdsc_aead_encap()` / `cnstr_shdsc_aead_decap()` / `cnstr_shdsc_aead_givencap()`
  - `cnstr_shdsc_gcm_encap()` / `cnstr_shdsc_gcm_decap()`
  - `cnstr_shdsc_rfc4106_encap()` / `cnstr_shdsc_rfc4106_decap()`
  - `cnstr_shdsc_rfc4543_encap()` / `cnstr_shdsc_rfc4543_decap()`
  - `cnstr_shdsc_chachapoly()`
  - `cnstr_shdsc_skcipher_encap()` / `cnstr_shdsc_skcipher_decap()`
  - `cnstr_shdsc_xts_skcipher_encap()` / `cnstr_shdsc_xts_skcipher_decap()`
  - `cnstr_desc_skcipher_enc_dec()`
  - `cnstr_desc_protected_blob_decap()`
- Core input structure:
  - `struct alginfo` is not defined here, but this file assumes it carries algorithm selector bits, key length metadata, DMA pointers, inline key pointers, protected-key fields, and CAAM key command options.
- Internal helpers:
  - `aead_append_src_dst()` emits the common FIFO load/store sequence for AEAD payload movement.
  - `append_dec_op1()` emits decrypt class-1 operations and handles the AES shared-descriptor DK bit case.
  - `init_sh_desc_key_aead()` builds the common shared-descriptor prologue for combined auth+enc AEAD cases.
  - `skcipher_append_src_dst()` emits the common class-1 FIFO load/store sequence for skcipher payload movement.
- Descriptor construction primitives come from `desc_constr.h`, such as `init_sh_desc()`, `append_operation()`, `append_seq_fifo_load()`, `append_math_*()`, `append_jump()`, `set_jump_tgt_here()`, `append_move()`, and `append_key*()`.

## Control Flow

Most functions follow a fixed pattern:

1. Initialize a shared descriptor or job descriptor with `init_sh_desc()` or `init_job_desc()`.
2. Emit a `JUMP_COND_SHRD` prologue so key loading is skipped when the descriptor is already shared by hardware.
3. Load inline or DMA-backed keys depending on `alginfo` state.
4. Program CAAM operation words for class 1, class 2, or protocol engines.
5. Use CAAM math registers (`REG0`, `REG2`, `REG3`, `VARSEQINLEN`, `VARSEQOUTLEN`, `DPOVRD`) to derive AAD, IV, payload, and ICV lengths.
6. Emit FIFO load/store and MOVE instructions that map the host request layout onto the hardware engine’s expected stream layout.
7. Optionally self-patch earlier MOVE instructions with `set_move_tgt_here()` when descriptor length-dependent workarounds are needed.
8. End with debug descriptor dumps via `print_hex_dump_debug()`.

Representative mode-specific behavior:

- Null-auth AEAD descriptors authenticate data while moving message bytes through FIFO paths without class-1 encryption. They self-patch MOVE lengths because not all SEC revisions support `MOVE_LEN`.
- Combined auth+enc AEAD descriptors use `init_sh_desc_key_aead()` to preload auth and cipher keys, optionally preload RFC3686 nonce material, then sequence class 2 authentication around class 1 cipher processing.
- GCM and RFC4106/RFC4543 descriptors perform more branchy handling of zero-length AAD or payload by inserting conditional jumps on CAAM math results.
- `cnstr_shdsc_aead_givencap()` handles hardware-generated IVs by either generating random IV material or reusing RFC3686-provided IV input, then copying IV bytes into both output and authentication flow.
- `cnstr_shdsc_chachapoly()` runs class 1 and class 2 engines together and has a separate IPsec path keyed off `ivsize != CHACHAPOLY_IV_SIZE`.
- `cnstr_desc_skcipher_enc_dec()` is a direct job descriptor path using explicit input/output pointers rather than the shared-descriptor flow used by QI.
- `cnstr_desc_protected_blob_decap()` is a protocol operation path for unwrapping CAAM protected blobs, optionally chaining to another descriptor.

## Dependencies

- Local CAAM headers:
  - `compat.h`
  - `desc_constr.h`
  - `caamalg_desc.h`
- SoC-specific blob support:
  - `<soc/fsl/caam-blob.h>` for blob overhead and protocol constants.
- The file relies heavily on CAAM descriptor opcode macros, FIFO flags, math register constants, and operation selectors that are defined outside this file.
- Debug output depends on kernel dump helpers such as `print_hex_dump_debug()`.

## Integration Points

- `caamalg_qi.c` uses many of the exported shared-descriptor builders to populate `struct caam_ctx.sh_desc_enc` and `sh_desc_dec`.
- Non-QI CAAM algorithm paths can also reuse these builders because the file is exported with `EXPORT_SYMBOL`.
- The protected-blob and direct skcipher job-descriptor builders integrate with code paths that submit explicit job descriptors instead of using prebuilt shared descriptors.
- The descriptor-length macros declared in `caamalg_desc.h` are coupled to the instruction counts emitted here; callers use those macros when deciding whether key material can be inlined into the hardware descriptor buffer.

## Risks

- Descriptor correctness is extremely sensitive to instruction ordering, offset constants, and hardware-era differences. A small change in FIFO sequencing or math register usage can silently corrupt ciphertext, tags, or IV handling.
- Several paths implement hardware workarounds by self-patching descriptor buffers after emitting placeholder MOVE instructions. Those sequences depend on exact spacing assumptions and are easy to break during maintenance.
- `append_dec_op1()` contains AES-specific DK-bit handling that diverges from non-AES decrypt setup. Reuse without understanding the shared-descriptor condition can create mode-specific regressions.
- QI and non-QI flows are multiplexed in many functions via `is_qi`; a refactor that validates only one path could break the other.
- RFC3686, RFC4106, RFC4543, and XTS all reinterpret parts of the key or IV stream. Misunderstanding those layouts would produce interoperable-looking but incorrect descriptors.
- This file assumes the descriptor-size constants in the header remain synchronized with the actual emitted instruction counts. Drift there can make caller-side inline-key decisions unsafe.

## Test/Build Signals

- Build-time signal is mainly successful compilation against CAAM opcode macros and `struct alginfo` fields used here; this file has no self-tests.
- Runtime confidence comes from:
  - descriptor debug dumps generated by `print_hex_dump_debug()`,
  - successful encrypt/decrypt/authenticate round trips in the higher-level CAAM algorithm drivers,
  - absence of CAAM job-ring status errors when descriptors are submitted.
- Because the logic is hardware-facing, the strongest signals are integration tests that exercise each exported builder via the crypto API on actual CAAM-enabled hardware, especially edge cases around zero-length AAD/payload, RFC modes, generated IVs, and XTS.
