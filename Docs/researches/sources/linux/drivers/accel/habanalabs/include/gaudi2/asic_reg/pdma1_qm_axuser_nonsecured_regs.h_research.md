# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma1_qm_axuser_nonsecured_regs.h

## Purpose
This header defines the AXUSER register addresses for the `PDMA1_QM_AXUSER_NONSECURED` block. It appears to be the queue-manager-facing, non-secured AXI attribute bank for PDMA1, mirroring the same attribute categories as the core-context AXUSER block while being scoped to the non-secured QM access path.

## Important APIs/data structures
- The usable API is the `mmPDMA1_QM_AXUSER_NONSECURED_*` macro family.
- High-bandwidth attribute registers include `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_EMEM_CPAGE`, and `HB_CORE`.
- Explicit override registers are present for write and read directions via `HB_WR_OVRD_LO`, `HB_WR_OVRD_HI`, `HB_RD_OVRD_LO`, and `HB_RD_OVRD_HI`.
- Coordination and lock control are exposed through `E2E_COORD`, `LB_COORD`, `LB_LOCK`, and `LB_OVRD`, with reserved placeholders maintaining the layout.
- There are no field masks in this file, so the data structure is effectively the register map itself.

## Control flow
- The file is declarative only; the implied flow is configuration-before-use.
- Software likely sets non-secured queue-manager AXI identity and policy first, then enables specific overrides for read/write metadata when needed.
- The split between HB and LB registers suggests separate tuning for high-bandwidth transactions and local/low-bandwidth coordination.
- Because the block is explicitly marked non-secured, a higher-level configuration path probably selects these registers only for the non-secure queue-manager context.

## Dependencies
- This header relies on driver-side MMIO code and on external knowledge of the AXUSER bit encodings.
- It is closely related to `pdma1_core_ctx_axuser_regs.h`; the two files are parallel address maps for adjacent AXUSER consumers.
- It also depends conceptually on security/domain management in the PDMA stack, because the block naming distinguishes non-secured traffic from other contexts.

## Integration points
- It integrates with the PDMA1 queue manager rather than the core execution context, providing AXI metadata knobs for QM-issued traffic.
- The ASID/MMU/QoS/override registers tie it into IOMMU policy, coherency policy, and NoC/fabric behavior.
- Low-bandwidth coordination/lock registers suggest interaction with a bus segment or sideband control path distinct from the main DMA data path.
- The address map is likely consumed by queue-manager initialization or security-domain setup code that chooses secure vs. non-secure transaction attributes.

## Risks
- The similarity to `pdma1_core_ctx_axuser_regs.h` raises a real integration risk: using the wrong register bank for a given path could silently program the wrong AXUSER context.
- As with other address-only headers, there is no type safety around the override payloads or register sequencing.
- Security-domain confusion is the main semantic risk here; the `NONSECURED` qualifier matters.
- Partial updates to low/high override halves can leave stale AXUSER values live on the fabric.

## Test/build signals
- The header is syntactically simple and should compile anywhere these macros are referenced.
- The one-to-one structural correspondence with the core-context AXUSER map is a good review signal; it suggests generator consistency across similar hardware blocks.
- There are no direct tests. Useful validation signals would be successful non-secure PDMA1 queue traffic, correct ASID tagging, expected QoS/ordering behavior, and no accidental bleed-over into secured contexts.
- The auto-generated notice again indicates that long-term correctness depends more on register-database generation than on manual maintenance.
