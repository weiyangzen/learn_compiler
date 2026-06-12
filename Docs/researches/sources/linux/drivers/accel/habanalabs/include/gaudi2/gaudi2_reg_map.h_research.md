# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_reg_map.h

## Purpose
This header defines Gaudi2 register aliases for scratchpad, status, boot, watchdog, telemetry, and cross-processor communication registers. It translates generic driver concepts into specific MMIO register symbols.

## Important APIs/Data Structures
- Scratchpad aliases such as `mmPID_STATUS_REG`, `mmARM_STATUS_REG`, `mmCPU_CMD_STATUS_TO_HOST`, `mmCPU_BOOT_ERR0`, and `mmCPU_BOOT_ERR1`.
- Host-interrupt polling aliases such as `mmGIC_TPC_QM_IRQ_CTRL_POLL_REG`, `mmGIC_HOST_PI_UPD_IRQ_POLL_REG`, and related scratchpad-backed poll registers.
- Reset and update state aliases such as `mmRST_SRC`, `mmCOLD_RST_DATA`, `mmUPD_STS`, and `mmUPD_CMD`.
- PID command/response aliases for ARC communication.
- Watchdog GPIO aliases and profiler register alias `mmSTM_PROFILER_SPE_REG`.
- ARM-to-ARC1 boot-interface message registers such as `mmARM_MSG_BOOT_ERR_SET` and `mmMGMT_MSG_BOOT_DEV_STS`.

## Control Flow
The file is a naming layer, but it implies several flows: firmware status gets written into scratchpads and polled by the host; host interrupt conditions are surfaced through dedicated poll registers; boot and error state move between ARM and management ARC through a small set of spare registers; reset and update state survive or coordinate reset sequencing.

## Dependencies
Every alias resolves to register macros defined elsewhere, so this header depends on the broader Gaudi2 register-definition set. The comments are part of the contract, especially the note that `mmENGINE_ARC_IRQ_CTRL_POLL_REG` is a single overwrite-prone event slot.

## Integration Points
- Boot and reset state machines.
- Host interrupt and polling paths.
- Firmware command/telemetry exchange with ARC firmware.
- Watchdog toggling and trace/profiler enablement.

## Risks
- Alias indirection can obscure the real underlying register block during debugging.
- The single shared ARC IRQ scratchpad can lose intermediate events if producers race.
- Because this header binds semantics to scratchpad slots, mismatches with firmware conventions are high impact.

## Test/Build Signals
Compilation catches missing underlying register definitions. Runtime signals include correct firmware status polling, boot-error propagation, PID command exchange, and watchdog/profiler register accessibility on real hardware.
