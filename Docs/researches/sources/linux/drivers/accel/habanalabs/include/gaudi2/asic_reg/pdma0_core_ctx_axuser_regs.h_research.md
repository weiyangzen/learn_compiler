# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_axuser_regs.h

## Purpose
This header defines AXUSER policy registers for the `PDMA0_CORE_CTX` path. It lets software configure the metadata attached to PDMA context transactions on both high-bandwidth and local-bus interfaces.

## Important APIs/Data Structures
The interface is the standard 19-register AXUSER template: `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_RSVD`, `HB_EMEM_CPAGE`, `HB_CORE`, `E2E_COORD`, read/write override low/high words, and local-bus controls `LB_COORD`, `LB_LOCK`, `LB_RSVD`, `LB_OVRD`.

## Control Flow
The driver should program these attributes before committing or executing PDMA contexts. After that, DMA context traffic uses the selected translation, coherency, and QoS metadata. There is no local status reporting in this header; validation comes indirectly through PDMA operation and fault paths.

## Dependencies
This file complements `pdma0_core_ctx_regs.h`, which holds the actual context descriptor programming fields, and `pdma0_core_regs.h`, which exposes engine-wide behavior. It is also part of the aggregated Gaudi2 register include set.

## Integration Points
DMA setup code that cares about MMU domain, no-snoop behavior, ordering, or QoS integrates here. It is especially relevant when PDMA accesses different memory domains and needs explicit AXUSER shaping.

## Risks
Misconfigured AXUSER fields can produce DMA faults that look like bad descriptors rather than metadata errors. ASID, bypass, or snoop mistakes are particularly dangerous because they alter memory-translation or coherency semantics globally for the context path.

## Test/Build Signals
Build-time signal is macro availability. Runtime confidence would come from correct PDMA context execution under the configured memory-domain policy and the absence of translation/protection violations attributable to AXUSER metadata.
