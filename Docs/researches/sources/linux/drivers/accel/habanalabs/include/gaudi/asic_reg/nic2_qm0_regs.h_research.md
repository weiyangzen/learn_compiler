# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm0_regs.h

## Purpose
This header defines the auto-generated register map for the `NIC2_QM0` Gaudi queue-manager block. It exists to give software a stable set of symbolic names for MMIO offsets inside the `NIC2` first queue-manager instance. The register aperture begins at `0xD60000` and reaches `0xD60D00`, matching the same queue-manager layout seen in sibling instance headers but relocated to the `NIC2` address range.

## Important APIs/Data Structures
The entire file is a flat API of macros that model the internal sub-blocks of the queue manager:

- Global register family: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, security and non-secure property arrays, `GLBL_STS*`, `GLBL_MSG_EN_*`, `GLBL_AXCACHE`, and error-capture registers.
- Producer queues for indices `0..3`: base-address, size, producer-index, consumer-index, configuration, AXI read-user, and status registers.
- Completion queues for indices `0..4`: queue configuration, AXI read-user, runtime status, pointer registers, transfer sizes, control registers, status mirrors, and IFIFO counters.
- Command processor banks: message base-address tables `0..3`, local-DMA offset registers, fence read-data and counters for four fence groups, execution status, current-instruction snapshots, barrier configuration, debug words, and AXI user properties.
- Arbitration banks: weighted-round-robin configuration, master credit tables `0..31`, push-offset tables `0..31`, slave/master relationship control, inflight-message limits, base pointers, state/status registers, and arbitration error reporting.
- Fabric and miscellaneous registers: congestion-management (`CGM_*`), local-range bounds, strict-priority settings, high-bandwidth and low-bandwidth rate-limit registers, indirect APB gateway registers, and global memory-init busy indication.

## Control Flow
No software control structures exist here, but the register families imply a hardware lifecycle:

1. Set global and security policy using the `GLBL_*` registers.
2. Provision producer-queue rings and their flow-control state through `PQ_*`.
3. Provision completion queues and expose buffers through `CQ_*`.
4. Configure command-processor message destinations, DMA offsets, and synchronization primitives with `CP_*`.
5. Tune arbitration credits and scheduler behavior via `ARB_*`.
6. Observe health using the various `*_STS`, `*_CNT`, and error-capture registers.

The address jumps are also informative. For example, arbitration starts at `0xD60A00`, separating scheduling logic from queue-buffer and command-processor registers earlier in the range.

## Dependencies
This file has no compile-time dependencies other than the C preprocessor and a consumer that includes it. It does not define helper functions, field masks, or derived abstractions. Within the listed source files, it stands alone as a raw hardware-description artifact.

## Integration Points
- Any driver code addressing `NIC2` queue-manager instance `QM0` would use these macros to select the correct MMIO offsets.
- Producer and completion queue management code can map directly onto the `PQ_*` and `CQ_*` symbols.
- Fence, barrier, and DMA-control logic can integrate with the `CP_*` register families.
- Traffic shaping, fairness, and credit accounting logic integrate with the `ARB_*`, `CGM_*`, and rate-limit registers.
- Error handling or diagnostics can integrate with `GLBL_ERR_*`, `ARB_ERR_*`, and `IND_GW_APB_STATUS`.

## Risks
- The file is safe only if paired with the correct base MMIO mapping for `NIC2_QM0`; using it with another instance would silently hit the wrong addresses.
- There is no semantic guidance for bit layout or valid programming order, so misuse is easy without complementary documentation or call-site code.
- The split between four producer queues and five completion/CP lanes is non-obvious and could lead to off-by-one logic in generic consumers.
- The generator-preserved names include unusual spellings such as `CHOISE`, so handwritten consumers must match exact identifiers.
- Since the file is generated, local modifications would be fragile and likely lost on regeneration.

## Test/Build Signals
- Successful preprocessing/compilation after inclusion is the only immediate build-time signal.
- The monotonically increasing addresses and repeated per-lane strides are internal consistency checks that suggest the output is structurally valid.
- Runtime readiness and fault diagnosis can use `GLBL_MEM_INIT_BUSY`, queue status registers, command-processor status, arbitration status, and error-capture registers.
- The header contains no executable code, so validation must come from integration tests, hardware bring-up sequences, or MMIO smoke tests aimed specifically at `NIC2_QM0`.
