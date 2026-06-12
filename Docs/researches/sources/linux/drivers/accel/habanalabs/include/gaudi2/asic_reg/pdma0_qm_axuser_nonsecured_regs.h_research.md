# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_axuser_nonsecured_regs.h

## Purpose
This header defines AXUSER policy registers for non-secured transactions emitted by the `PDMA0_QM` queue manager. It separates non-secure metadata from the secured variant in a dedicated address range.

## Important APIs/Data Structures
The exported interface is the common AXUSER policy set: high-bandwidth ASID/MMU/order/no-snoop/QoS/core fields, read/write override words, and local-bus coordination/override fields. The `NONSECURED` prefix is the significant semantic distinction.

## Control Flow
The queue-manager driver programs these registers before allowing non-secure QMAN traffic to flow. After setup, non-secured accesses inherit the configured AXUSER attributes automatically.

## Dependencies
This file complements `pdma0_qm_axuser_secured_regs.h`, `pdma0_qm_arc_aux_regs.h`, and the main PDMA queue-manager register map available elsewhere in the tree. It is part of the Gaudi2 queue-manager policy surface.

## Integration Points
Security-aware queue-manager setup integrates here when the driver needs different metadata for secure and non-secure memory transactions. It is especially relevant in systems that partition traffic by MMU domain or access trust level.

## Risks
Mixing secure and non-secure policy is a clear hazard. Programming the non-secured block with the wrong ASID, bypass, or coherency settings can create either access failures or unintended privilege bleed between trust domains.

## Test/Build Signals
Build signal is limited to macro availability. Runtime validation would come from successful non-secure queue-manager traffic and clean isolation behavior relative to the secured AXUSER policy block.
