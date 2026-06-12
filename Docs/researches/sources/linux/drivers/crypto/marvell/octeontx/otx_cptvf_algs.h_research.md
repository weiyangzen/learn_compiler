# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf_algs.h

## Purpose
Defines the VF-side crypto request vocabulary and software context structures used to build OcteonTX CPT symmetric crypto and AEAD commands.

## Important APIs/Data Structures
- Enums define request classes, major opcodes, request target type, cipher identifiers, MAC identifiers, and AES key length encodings.
- `union otx_cpt_encr_ctrl` and `union otx_cpt_offset_ctrl_word` model hardware control words consumed by request builders.
- `struct otx_cpt_fc_ctx` is the packed flexi-crypto context containing encryption state and HMAC data.
- `struct otx_cpt_enc_ctx`, `struct otx_cpt_des3_ctx`, and `struct otx_cpt_aead_ctx` are the Linux crypto transform contexts.
- Declares `otx_cpt_crypto_init()` and `otx_cpt_crypto_exit()` for VF probe/remove integration.

## Control Flow
- This header is declarative.
- `otx_cptvf_algs.c` fills these structures before passing them to the request manager.
- The encoded enums and bitfields determine how the microcode interprets each request.

## Dependencies
- Includes the shared OcteonTX CPT mailbox/type header and Linux hash interfaces.
- Depends on request-manager types indirectly through `struct otx_cpt_req_ctx`.

## Integration Points
- Acts as the contract between Linux crypto transform state, request-building code, and the CPT microcode command format.

## Risks
- Bitfield layout and enum value stability are critical because these values become wire-format inputs to hardware or microcode.
- Key buffers are sized to maximum combined auth/encryption usage, so misuse can cause subtle truncation or overlap bugs.

## Test/Build Signals
- Build signal: compilation of `otx_cptvf_algs.c` and request-manager code depends on these types matching expectations.
- Runtime signals appear as correct opcode generation, key-length encoding, and HMAC context formatting during crypto operations.
