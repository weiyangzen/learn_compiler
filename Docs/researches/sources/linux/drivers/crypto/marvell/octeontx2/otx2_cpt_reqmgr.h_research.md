# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cpt_reqmgr.h

## Purpose
This header defines the software-side CPT request model: request descriptors, pending queue entries, SG list formats, control words, instruction metadata, and the inline helpers that allocate/map SG-backed request buffers. It is the bridge between Linux crypto requests and the low-level CPT instruction queue.

## Important APIs/data structures
- `struct otx2_cptvf_request`: core request parameters passed to hardware, including opcode, parameters, context pointer, and data length.
- `struct otx2_cpt_req_info`: top-level software request state, including callback, input/output buffer lists, flags, request type, encryption direction, and trunc-HMAC state.
- `struct otx2_cpt_inst_info`: per-submitted instruction metadata used for DMA mappings, completion polling, cleanup, and callback context.
- `struct otx2_cpt_pending_entry` and `struct otx2_cpt_pending_queue`: ring-buffer state for in-flight operations.
- `struct otx2_cpt_iq_command` plus `union otx2_cpt_iq_cmd_word0`/`word3`: pre-hardware command words later copied into `union otx2_cpt_inst_s`.
- `struct otx2_cpt_sglist_component` and `struct cn10kb_cpt_sglist_component`: CN9K and CN10K SG wire formats.
- `otx2_cpt_info_destroy()`: unmaps DMA and frees an `otx2_cpt_inst_info`.
- `setup_sgio_components()` and `sgv2io_components_setup()`: map buffers and serialize SG components into CN9K/CN10K list formats.
- `otx2_sg_info_create()` and `cn10k_sgv2_info_create()`: allocate aligned request memory, build SG lists, map them, and derive result-buffer addresses.

## Control flow
- Request-assembly code fills `struct otx2_cpt_req_info`, then chooses either `otx2_sg_info_create()` or `cn10k_sgv2_info_create()` via `cpt_hw_ops->cpt_sg_info_create`.
- The SG helpers map each input/output fragment with `dma_map_single()`, serialize the hardware SG table, then map the combined control/data area for CPT consumption.
- Cleanup is symmetric: `otx2_cpt_info_destroy()` unmaps the aggregate DPTR mapping first, then each input/output DMA mapping, then frees the instruction info.

## Dependencies
- Includes `otx2_cpt_common.h` for core types like `union otx2_cpt_res_s` and engine-type enums.
- Uses generic DMA, PCI, crypto-async-request, and kernel memory APIs through transitive includes.
- The CN10K path depends on the caller choosing `cn10k_sgv2_info_create()` only on compatible hardware.

## Integration points
- `otx2_cptvf_reqmgr.c` consumes these types to queue, submit, and retire requests.
- `otx2_cptvf_algs.c` fills `struct otx2_cpt_req_info` for skcipher and AEAD operations.
- `otx2_cptlf.h` stores pending queues and function pointers to the SG-creation helpers.
- `otx2_cptpf_ucode.c` reuses request/instruction definitions when issuing `LOAD_FVC`.

## Risks
- Alignment rules are strict: `OTX2_CPT_DPTR_RPTR_ALIGN` and `OTX2_CPT_RES_ADDR_ALIGN` must match hardware expectations or completions/results become invalid.
- DMA cleanup is partially decentralized; callers must ensure `otx2_cpt_info_destroy()` is always reached on all failure/completion paths.
- SG mapping errors after partial success require correct rollback; both SG helpers implement that, but downstream code must not reuse half-built request state.
- The request header stores counts and lengths in hardware-specific endian/layout formats, so cross-platform reuse without device gating would be unsafe.

## Test/build signals
- Build signal: this header is included by LF, VF algorithms, VF request manager, and PF microcode code, so type/API breakage will surface widely.
- Runtime signal: successful DMA mapping, SG submission, and completion cleanup are prerequisites for all crypto operations and capability discovery.
