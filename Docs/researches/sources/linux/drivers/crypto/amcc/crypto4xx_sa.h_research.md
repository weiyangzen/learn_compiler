# Research: sources/linux/drivers/crypto/amcc/crypto4xx_sa.h

## Purpose
Defines the Security Association layout used by the PPC4xx engine for symmetric crypto and AEAD operations. It models command-word bitfields, state-record layout, and concrete dynamic SA shapes for AES, CCM, and GCM variants.

## Important APIs/Data Structures
- `union dynamic_sa_contents`, `union sa_command_0`, and `union sa_command_1`: packed bitfield views for the hardware command words.
- Algorithm/mode constants such as `SA_CIPHER_ALG_AES`, `CRYPTO_MODE_CTR`, `SA_HASH_ALG_GHASH`, and `SA_LOAD_IV_FROM_STATE`.
- `struct dynamic_sa_ctl`: the shared command prefix copied into every request's shadow SA.
- `struct sa_state_record`: saved IV/hash state and digest output area.
- Concrete SA structs and size/content macros such as `dynamic_sa_aes128`, `dynamic_sa_aes128_ccm`, and `dynamic_sa_aes128_gcm`.

## Control Flow
The header is declarative, but it directly shapes how `crypto4xx_alg.c` builds request templates: setkey functions populate `dynamic_sa_ctl`, copy keys into the right field, and choose SA size/content macros from this file. `crypto4xx_core.c` later copies those SAs into per-packet shadow buffers and patches the state-record pointer field.

## Dependencies
Included by `crypto4xx_core.h` and therefore shared across algorithm and core code. It depends only on basic kernel types.

## Integration Points
- `crypto4xx_alg.c` uses the constants and struct layouts to create inbound/outbound SA templates.
- `crypto4xx_core.c` stores `struct sa_state_record` instances per packet and reads them back during completion to restore IVs or authentication tags.

## Risks
Bitfield definitions encode the hardware programming model; any accidental change in ordering or sizing is catastrophic but may compile cleanly. The file also embeds assumptions about how much room each AES/AEAD SA variant needs, so size macros and content masks must stay in lockstep with the actual struct layout.

## Test/Build Signals
The practical signal is whether setkey/setup code in `crypto4xx_alg.c` produces working hardware requests. Failures rooted here typically appear as wrong mode selection, broken IV handling, or invalid AEAD tag behavior rather than compile errors.
