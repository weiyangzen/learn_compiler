# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_secured_regs.h

## Purpose
This header defines AXUSER policy registers for secured `PDMA0_QM` transactions. It is the secure counterpart to the non-secured queue-manager AXUSER block and carries the same metadata categories in a separate trust-scoped register window.

## Important APIs/Data Structures
The register set matches the standard AXUSER template: high-bandwidth ASID, MMU bypass, ordering, snoop, QoS, and override controls plus local-bus coordination and override fields. The key semantic is that these settings apply to the secured path.

## Control Flow
Software configures the secured AXUSER attributes during queue-manager initialization, before secured traffic is issued. There is no local feedback register in this header; the programmed policy takes effect on subsequent secured accesses.

## Dependencies
This header is paired with `pdma0_qm_axuser_nonsecured_regs.h` and with the broader PDMA queue-manager register space. It is typically surfaced through the Gaudi2 umbrella register header.

## Integration Points
Trusted DMA submission or firmware-controlled queue-manager flows integrate here when they require different metadata than the non-secure path. The separation allows one queue manager to participate in multiple security domains.

## Risks
Secure-path metadata errors can be worse than non-secure ones because they can undermine isolation guarantees or block privileged traffic entirely. The absence of explicit validation fields in the header means mistakes will likely surface only as downstream access or coherency faults.

## Test/Build Signals
Compile-time signal is only successful inclusion. Runtime confidence would come from correct behavior of secured queue-manager transactions and expected separation from the non-secured AXUSER policy.
