# Research: sources/linux/include/linux/dma/ti-cppi5.h

## Purpose
This header defines the descriptor layout and inline manipulation API for Texas Instruments CPPI5 DMA descriptors. It covers host descriptors, monolithic descriptors, transfer request descriptors, transfer request records, and transfer response records used by TI UDMA-style hardware.

## Important APIs/data structures
- `struct cppi5_desc_hdr_t`, `struct cppi5_host_desc_t`, `struct cppi5_monolithic_desc_t`, and `struct cppi5_desc_epib_t` describe packed packet descriptor memory layouts.
- `CPPI5_INFO*`, `CPPI5_TR_*`, and `CPPI5_TR_RESPONSE_*` macros encode the bit positions, masks, type values, size limits, and return-policy fields used by hardware descriptors.
- Host descriptor helpers initialize descriptors, size them, set packet/flow IDs, return policy, packet length, packet type, protocol-specific flags, buffer pointers, EPIB/PSDATA/SWDATA offsets, and linked buffer descriptors.
- TR helpers define `enum cppi5_tr_types`, event sizes, triggers, trigger types, `cppi5_tr_flags_t`, TR record structures for type 0/1/2/3/15, response status enums, and helpers such as `cppi5_trdesc_init()`, `cppi5_tr_init()`, `cppi5_tr_set_trigger()`, and `cppi5_tr_csf_set()`.

## Control flow
Callers generally calculate descriptor size, allocate aligned coherent memory, initialize the descriptor header, fill packet metadata and buffer addresses, then submit the descriptor to a hardware ring outside this header. Receive/completion paths inspect descriptor type, error flags, packet IDs, tags, status fields, and optional data pointers using inline bit extraction.

For TR descriptors, callers initialize the descriptor header with record count/record size/reload fields, initialize each TR record flag word, optionally configure triggers/configuration-specific flags, then parse `struct cppi5_tr_resp_t` records after completion.

## Dependencies
The file depends on Linux bit helpers (`BIT`, `GENMASK`, `ALIGN`, `ffs`), DMA address types, packed/aligned attributes, and `print_hex_dump()` for descriptor dumps. It assumes hardware-defined little memory layouts through packed structures and exact bitfields.

## Integration points
This is a low-level contract for TI DMA engine, networking, and peripheral drivers that construct CPPI5 descriptors before ringing UDMA queues. It also integrates with completion/error handling because response status and teardown-complete detection are defined here.

## Risks
The helpers trust caller-supplied sizes and flags; invalid TR sizes, descriptor counts, PSDATA sizes, return rings, or unaligned backing storage can produce descriptors hardware rejects. Pointer arithmetic on optional EPIB/PSDATA/SWDATA depends on the descriptor having been allocated large enough. Several fields are masked rather than range-checked, so oversized values silently truncate.

## Test/build signals
Build coverage comes from drivers that include this header and compile descriptor setup paths. Runtime signals include successful DMA submission/completion, correct packet length/flow/tag extraction, absence of TR response errors, and useful `cppi5_desc_dump()` output during failures.
