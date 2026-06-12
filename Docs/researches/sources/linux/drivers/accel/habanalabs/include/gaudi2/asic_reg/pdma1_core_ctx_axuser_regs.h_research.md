# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_core_ctx_axuser_regs.h

## Purpose
This header defines the AXUSER-related register addresses for the `PDMA1_CORE_CTX_AXUSER` block on Gaudi2. It exposes the addressable knobs used to shape AXI transaction context for the PDMA1 core path, including ASID, bypass/ordering/snoop attributes, QoS, end-to-end coordination, and explicit read/write override fields.

## Important APIs/data structures
- The API is the `mmPDMA1_CORE_CTX_AXUSER_*` macro family.
- High-bandwidth context registers include `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_EMEM_CPAGE`, and `HB_CORE`.
- Override registers are split into low/high halves for writes and reads: `HB_WR_OVRD_LO`, `HB_WR_OVRD_HI`, `HB_RD_OVRD_LO`, and `HB_RD_OVRD_HI`.
- Coordination registers include `E2E_COORD`, `LB_COORD`, `LB_LOCK`, and `LB_OVRD`, with reserved slots preserved in the map via `HB_RSVD` and `LB_RSVD`.
- There are no C structs or helper functions; the register namespace itself is the data model.

## Control flow
- The file contains no runtime logic, but the address order suggests a straightforward programming flow.
- Software would first set baseline AXI identity and behavior attributes for the high-bandwidth path, then optionally load explicit override words, then configure low-bandwidth coordination/lock behavior.
- Read and write paths are intentionally separated by distinct override register pairs, implying that the caller can tune request metadata independently for each direction.
- The presence of both HB and LB coordination registers suggests configuration is done before traffic starts rather than per-request in software.

## Dependencies
- This file depends on surrounding driver code to perform the actual MMIO accesses.
- It is semantically related to other AXUSER headers in the same directory, especially the non-secured QM variant for PDMA1.
- Correct use depends on the driver knowing the meaning of each AXUSER bit layout; this header supplies addresses only, not field encodings.

## Integration points
- This block integrates with the PDMA1 core data path by providing the AXI metadata/control side of transactions rather than queue management.
- It likely works alongside MMU and IOMMU configuration because `HB_ASID` and `HB_MMU_BP` expose address-space and bypass semantics.
- The override registers provide an integration point for security, coherency, QoS, or fabric-policy code that needs to stamp custom AXUSER values onto DMA traffic.
- The LB coordination and lock registers suggest interaction with a lower-bandwidth bus segment or sideband path used by the core context.

## Risks
- The file gives only addresses, so mixing the wrong value format into an override register is an easy integration bug.
- Register names are semantically dense; `MMU_BP`, `STRONG_ORDER`, `NO_SNOOP`, and `RD_ATOMIC` imply meaningful fabric behavior that could affect correctness or performance if misused.
- Separate low/high override words create width and ordering risks if software updates only one half.
- Reserved address slots indicate the layout may be hardware-constrained; software should not infer writable semantics for unnamed/reserved fields nearby.

## Test/build signals
- The header is minimal and structurally clean: include guard, 19 register macros, no executable code.
- Naming regularity is a good validation signal: the map is compact and groups HB, override, and LB registers coherently.
- There are no direct tests. Validation would come from successful PDMA1 traffic with expected AXI metadata behavior, especially ASID isolation, QoS changes, snoop/ordering policy, and override readback if supported.
- The auto-generated banner indicates build-time correctness is mostly syntactic; runtime confidence depends on hardware bring-up and integration tests.
