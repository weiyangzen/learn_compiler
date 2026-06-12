# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_masks.h

## Purpose
This header is the bitfield companion to the `NIC0_QM0` queue-manager register map. Instead of register addresses, it defines `SHIFT` and `MASK` constants for extracting or composing fields inside the queue-manager registers. It is the semantic layer that turns raw MMIO words into structured control bits.

## Important APIs/Data Structures
The API surface is a set of bitfield constants following a uniform pattern:
- `<REGNAME>_<FIELD>_SHIFT`
- `<REGNAME>_<FIELD>_MASK`

Major field families visible in the file:
- global enable/stop/flush fields: `GLBL_CFG0_*`, `GLBL_CFG1_*`
- protection and error policy: `GLBL_PROT_*`, `GLBL_ERR_CFG_*`
- security tagging: `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*` with `ASID` and `MMBP`
- top-level idle/stop/error reporting: `GLBL_STS0_*`, `GLBL_STS1_*`, `GLBL_MSG_EN_*`
- queue sizing and progress: `PQ_*`, `CQ_*` value fields, credits, free counts, inflight counts, empty/busy flags
- command-processor state: `CP_*` fields for message addresses, LDMA offsets, fence counters/data, current instruction, barrier config, and debug
- arbitration/error fields: `ARB_*`
- traffic-shaping and indirect gateway fields: `CGM_*`, `HBW_*`, `LBW_*`, `IND_GW_APB_*`
- fault capture/value mirrors: `GLBL_ERR_ADDR_*`, `GLBL_ERR_WDATA`, `GLBL_MEM_INIT_BUSY`

The most important data structure is the field-pair convention itself. Driver code can construct register values by shifting a field into place and masking it, or decode status by applying mask-then-shift extraction.

## Control Flow
The implied control flow is register composition and decoding:
1. Software chooses enable/disable, stop, flush, protection, ASID, credit-limit, and other field values.
2. It builds MMIO words using the mask/shift pairs and writes them to the address registers defined in the paired `nic0_qm0_regs.h`.
3. During runtime, software reads back global, PQ, CQ, CP, and arbitration status registers.
4. It decodes idle flags, busy bits, error bits, fence overflow/underflow bits, and gateway readiness/errors using these field definitions.

This header therefore does not define sequence on its own; it defines the encoding rules used in every sequence targeting NIC0_QM0.

## Dependencies
This file is semantically dependent on the paired register-address map in `nic0_qm0_regs.h`. On its own, it cannot be used to access hardware because it has no register offsets.

It also depends on a driver-side convention for bitfield helpers, whether open-coded or abstracted, to combine:
- `value << SHIFT`
- `value & MASK`
- `(reg & MASK) >> SHIFT`

## Integration Points
- Direct pairing with `nic0_qm0_regs.h`: the masks give meaning to the raw registers defined there.
- Queue-manager control path: enable, flush, queue credit, and fence fields align with the QMAN programming model also seen in the register-map headers for `MME2_QM`, `NIC0_QM0`, and `NIC0_QM1`.
- Security/address-space setup: the `ASID` and `MMBP` fields are an integration point with translation/protection policy.
- Error handling: `GLBL_STS1_*`, `GLBL_MSG_EN_*`, indirect-gateway status, and error-address fields connect this header to the driver’s interrupt and fault-decoding code.

## Risks
- Mask misuse: writing masked values without first shifting into place, or double-shifting extracted values, is an easy source of silent bugs.
- Width assumptions: many fields are full-width `0xFFFFFFFF`, but some are narrow or sparse; generic helper code must respect each mask exactly.
- Repeated indexed fields: lane-specific fields such as `*_0` through `*_4` are repetitive and easy to mismatch against the wrong queue/context.
- Partial semantic coverage: this file defines encodings, not units or allowed ranges, so out-of-range values may still be syntactically representable.
- Cross-header drift: if masks and register addresses are generated from different schema revisions, decoding would be wrong even though compilation succeeds.

## Test/Build Signals
- Build signal: code using these constants compiles only if field names stay stable.
- Static review signal: every field comes as a shift/mask pair, which makes generator completeness easy to spot-check.
- Runtime signal: queue-manager tests should validate that encoded writes produce the expected decoded readback for enables, limits, busy flags, fence errors, and indirect-gateway readiness.
- Consistency signal: the field names closely mirror the register names in `nic0_qm0_regs.h`, which is a strong sign that both files are intended to be consumed together.
