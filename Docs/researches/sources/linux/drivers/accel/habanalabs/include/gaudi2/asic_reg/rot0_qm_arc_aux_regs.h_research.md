# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_arc_aux_regs.h

## Purpose
This auto-generated header defines the `ROT0_QM_ARC_AUX` MMIO block, which appears to be the ARC auxiliary control space attached to the rotator queue manager. It exposes ARC run/halt/reset controls, address-window programming, interrupt status, ECC diagnostics, AXI override knobs, DCCM queue management, and local bus fork/routing configuration.

## Important APIs/data structures
No functions or structs are present. The register map breaks into several coherent banks:
- ARC lifecycle and identity: `RUN_HALT_REQ/ACK`, `RST_VEC_ADDR`, `DBG_MODE`, `CLUSTER_NUM`, `ARC_NUM`, `ARC_RST`, `ARC_RST_REQ`, `WAKE_UP_EVENT`.
- Address windows: `SRAM_*`, `PCIE_*`, `CFG_*`, `HBM0..3_*`, general-purpose LSB/MSB address slots, and `ARC_REGION_CFG_0..15`.
- Context and software interrupts: `CONTEXT_ID_0..7`, `CID_OFFSET_0..7`, `SW_INTR_0..15`.
- Interrupt and exception handling: `IRQ_INTR_MASK_*`, `ARC_SEI_INTR_*`, `ARC_REI_INTR_*`, `ARC_EXCPTN_CAUSE`, halt masks.
- ECC and bus-termination diagnostics: DCCM/I-cache/D-cache ECC address and syndrome registers, `*_TERMINATE_*` controls for LBW/CBU/DCCM.
- AXI override/configuration: `CBU_*` and `LBU_*` user/cache/lock/prot overrides, max outstanding, early-bresp, force-response-ok.
- Queueing infrastructure: `DCCM_QUEUE_BASE_ADDR_*`, `SIZE_*`, `PI_*`, `CI_*`, `PUSH_REG_*`, occupancy/valid-entry counters, drop/warn/alert controls.
- Bus-forking and routing: `LBW_FORK_WIN_EN`, `QMAN_LBW_FORK_*`, `FARM_LBW_FORK_*`, `CBU_FORK_*`, duplicated/virtual engine LBW configuration.
- Ordering and misc: `ARC_AXI_ORDERING_*`, `ARC_ACC_ENGS_BUSER`, `MME_ARC_UPPER_DCCM_EN`.

## Control flow
The file is declarative, but the register names imply a multi-stage control flow:
1. Bring up or halt the ARC via run/reset vector registers.
2. Program memory windows and region configuration so the ARC can address SRAM, PCIe, CFG, HBM, and queue memory.
3. Configure interrupts, halt-on-error behavior, and ECC diagnostics.
4. Set up DCCM-backed queues and associated valid-entry masks.
5. Tune CBU/LBU AXI attributes and local-bus fork routing for interaction with QMAN and nearby engines.

This is the most firmware-like header in the set: it looks less like a simple engine register bank and more like the control plane for an embedded ARC microcontroller around QMAN.

## Dependencies
- Closely related to `rot0_qm_regs.h`, which defines the main queue-manager block that this ARC likely supervises or services.
- Related to `gaudi2.h` constants such as `NUM_OF_CQ_PER_QMAN`, `NUM_OF_PQ_PER_QMAN`, and ARC-count constants, which explain why the file contains repeated queue and context arrays.
- Depends on surrounding firmware/driver code to interpret the meaning of ARC interrupt IDs, region encodings, and queue entry formats.

## Integration points
- Firmware bootstrapping can use this block to set ARC reset vector, wake events, and address translation windows.
- Queue-management runtime code can coordinate DCCM queue pointers and shadow consumer indices with the main QMAN block.
- Error-handling and debug logic can capture ECC syndrome information and ARC exception causes here when rotator QMAN firmware misbehaves.
- Local-bus and CBU fork configuration integrates this microcontroller with broader Gaudi2 interconnect routing.

## Risks
- The register surface is large and spans lifecycle, memory mapping, and queueing; partial initialization would be difficult to diagnose.
- Several registers can override AXI responses or force `OK` responses, which is powerful but dangerous if misused.
- The presence of multiple terminate/response registers suggests the block can intentionally absorb bad accesses; that can hide integration bugs if debug settings leak into production paths.
- Region and fork-window programming is address-sensitive; incorrect masks could redirect ARC traffic to the wrong bus target.

## Test/build signals
- Build signal: macro-only include with stable naming and regular arrayed register groups.
- Runtime signal: correct setup would be reflected in ARC run/halt handshake behavior, advancing DCCM queue indices, and sensible interrupt/ECC status.
