# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_dup_eng_axuser_regs.h

## Purpose
This auto-generated header defines the MMIO addresses for the Gaudi2 `ARC_FARM_ARC0_DUP_ENG_AXUSER` block, prototype `AXUSER`. It exposes the AXI user-signal override and tagging registers for one duplicated ARC farm engine path.

## Important APIs/data structures
There are no functions or structs. The register namespace includes:
- High-bandwidth AXI user fields: `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_RSVD`, `HB_EMEM_CPAGE`, `HB_CORE`.
- Cross-cutting coordination/override registers: `E2E_COORD`, `HB_WR_OVRD_LO/HI`, `HB_RD_OVRD_LO/HI`.
- Low-bandwidth user fields: `LB_COORD`, `LB_LOCK`, `LB_RSVD`, `LB_OVRD`.

The naming indicates this block controls AXI sideband attributes for both HB and LB transactions.

## Control flow
The file is address-only, but its intended programming flow is inferable:
1. Software selects transaction identity and policy through ASID, QoS, snoop, ordering, and atomicity registers.
2. Optional override registers force write/read AXUSER encodings.
3. Low-bandwidth path coordination and locking are configured separately.
4. Downstream engines issue AXI transactions carrying those programmed attributes.

## Dependencies
Direct dependencies:
- None beyond preprocessor support.

Implicit dependencies:
- AXUSER field semantics from hardware documentation or companion masks not present in this file.
- MMU, QoS, and transaction-policy code that needs to control AXI sideband behavior.

## Integration points
- ARC or queue-manager traffic configuration for system interconnect accesses.
- MMU and address-space tagging via ASID and MMU bypass controls.
- Coherency/ordering policy management through strong-order and no-snoop settings.

This header is a low-level interconnect policy surface rather than a compute or scheduling API.

## Risks
- These registers likely affect memory ordering, coherency, translation, and QoS. Misprogramming them could create correctness bugs far from the call site.
- The header exposes only addresses; without masks or docs, precise field semantics remain external.
- Because overrides exist in both low/high halves, partial programming bugs are possible.

## Test/build signals
- Compile-time checking is minimal.
- Runtime validation would require transaction tracing, MMU-path tests, QoS/ordering checks, and any available interconnect debug instrumentation.
- The split between HB and LB controls is a useful structural cue for callers organizing policy setup.

