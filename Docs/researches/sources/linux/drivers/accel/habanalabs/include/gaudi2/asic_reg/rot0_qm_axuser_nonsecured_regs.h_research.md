# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_axuser_nonsecured_regs.h

## Purpose
This auto-generated header defines the non-secured AXUSER configuration registers for the rotator queue manager. It appears to control how non-secure QMAN traffic tags high-bandwidth and local-bus AXI transactions with ASID, snoop, QoS, ordering, and override metadata.

## Important APIs/data structures
The interface is a compact set of address macros:
- High-bandwidth attributes: `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_RSVD`, `HB_EMEM_CPAGE`, `HB_CORE`.
- End-to-end or override controls: `E2E_COORD`, `HB_WR_OVRD_LO/HI`, `HB_RD_OVRD_LO/HI`.
- Local-bus attributes: `LB_COORD`, `LB_LOCK`, `LB_RSVD`, `LB_OVRD`.

No bit masks are present here, so the full field layout must be defined elsewhere or be whole-register values.

## Control flow
There is no executable flow in the file. The likely use is straightforward:
1. Program the desired non-secure AXUSER defaults and overrides for HBW and LBW transactions.
2. Let queue-manager generated traffic inherit those attributes during descriptor or command processing.

## Dependencies
- Depends on `rot0_qm_regs.h`, where the QMAN block generates the transactions affected by these user fields.
- Depends on Gaudi2 memory-management concepts from `gaudi2.h`, especially `MAX_ASID`, because the presence of `HB_ASID` implies address-space tagging.
- Requires caller knowledge of the packed meaning of each register value; this header does not provide masks.

## Integration points
- MMU or IOMMU-facing code can use `HB_ASID` and `HB_MMU_BP` to influence translation behavior for rotator QMAN traffic.
- Performance tuning can use `HB_QOS`, snoop, and ordering controls.
- Debug or workaround code can force override values on reads and writes through the `HB_*_OVRD_*` and `LB_OVRD` registers.

## Risks
- Misprogramming AXUSER metadata can cause subtle coherency, QoS, or translation issues rather than immediate hard failures.
- The “nonsecured” scope matters; mixing secure and non-secure assumptions elsewhere in the stack could create access mismatches.
- Lack of inline field masks makes it easy to treat these as whole-register writes without understanding reserved bits.

## Test/build signals
- Build signal: simple macro header with a small, self-contained register set.
- Runtime signal: effects would be visible indirectly through transaction attributes, MMU behavior, and interconnect-level observability, not from any logic here.
