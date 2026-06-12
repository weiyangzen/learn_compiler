# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_req.h

## Purpose
This header defines the wire-format and software-format request structures used by the Nitrox crypto submission path. It encodes SE packet instructions, flexible crypto context layout, scatter/gather component formats, and helper routines for building request buffers around skcipher and AEAD work.

## Important APIs/Data Structures
- Request protocol types: `struct gphdr`, `union se_req_ctrl`, `struct se_crypto_request`.
- Context model: `enum flexi_cipher`, `enum flexi_auth`, `struct crypto_keys`, `struct auth_keys`, `union fc_ctx_flags`, `struct flexi_crypto_context`, `struct nitrox_crypto_ctx`.
- Request wrappers: `struct nitrox_kcrypt_request`, `struct nitrox_aead_rctx`, `struct nitrox_rfc4106_rctx`.
- Instruction format: `union pkt_instr_hdr`, `union pkt_hdr`, `union slc_store_info`, `struct nps_pkt_instr`, `struct aqmq_command_s`.
- Scatter/gather metadata: `struct nitrox_sgcomp`, `struct nitrox_sgtable`, `struct resp_hdr`, `struct nitrox_softreq`.
- Inline helpers for AES key-length mapping, buffer allocation, SG construction, completion-word initialization, and layout of source/destination request buffers.

## Control Flow
Most of the file is declarative, but the inline helpers define the canonical buffer-building flow. `alloc_src_req_buf` and `alloc_dst_req_buf` allocate per-request scratch areas. `nitrox_creq_set_src_sg` prepends IV data to the input SG list. `nitrox_creq_set_orh`, `nitrox_creq_set_comp`, and `nitrox_creq_set_dst_sg` build the destination layout as ORH, IV, destination payload, and completion bytes. Those helpers are consumed directly by skcipher and AEAD implementations before the request manager DMA-maps and submits the resulting structures.

## Dependencies
- Linux DMA-mapping and scatterlist facilities.
- AES constants from `<crypto/aes.h>`.
- Nitrox core device definitions from `nitrox_dev.h`.

## Integration Points
- `nitrox_skcipher.c` uses the inline helpers to allocate and assemble source/destination SG arrays.
- `nitrox_reqmgr.c` consumes `struct se_crypto_request`, `struct nitrox_softreq`, and the instruction/SG metadata to DMA-map and submit hardware commands.
- Context allocation/freeing code elsewhere relies on the context layout and `struct ctx_hdr`/`struct crypto_ctx_hdr` relationships documented here.

## Risks
- The packed bitfield layouts in `union fc_ctx_flags`, `union pkt_instr_hdr`, and `union pkt_hdr` are endian-sensitive; misuse would corrupt on-wire semantics.
- `create_multi_sg` uses `sg_virt`, so callers implicitly rely on linear, CPU-addressable source SG entries before DMA mapping.
- Several helpers perform pointer arithmetic between raw buffers and embedded scatterlist arrays; size mistakes would produce hard-to-debug memory corruption.

## Test/Build Signals
- Build signals: heavy use of inline helpers means many type and layout mistakes surface only when consumer files compile.
- Runtime signals: request manager completion depends on ORH and completion words being initialized to `PENDING_SIG`, and on SG component counts/lengths matching the hardware format.
- Good validation targets are skcipher requests that exercise IV-prepended input and ORH/completion-appended output layouts.
