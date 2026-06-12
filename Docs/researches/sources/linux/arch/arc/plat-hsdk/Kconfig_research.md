# Research: sources/linux/arch/arc/plat-hsdk/Kconfig

## Purpose
This Kconfig file enables support for the Synopsys ARC HS Development Kit SoC and selects the architectural and driver features the board support code depends on.

## Important APIs/data structures
- `menuconfig ARC_SOC_HSDK` is the single entry point.
- It selects ARC-specific execution features such as `ARC_HAS_ACCL_REGS`, `ARC_IRQ_NO_AUTOSAVE`, and `ARC_FPU_SAVE_RESTORE`.
- It also selects board-support drivers including `CLK_HSDK`, `RESET_CONTROLLER`, `RESET_HSDK`, and `HAVE_PCI`.

## Control flow
- When `ARC_SOC_HSDK` is enabled on `ISA_ARCV2`, the symbol pulls in the hardware capabilities and support drivers needed by `platform.c`.

## Dependencies
- Depends on `ISA_ARCV2`.
- Supplies configuration prerequisites for the HSDK platform object and reset/clock subsystems.

## Integration points
- Determines whether HSDK board support is represented in the ARC build and ensures dependent frameworks are enabled.

## Risks
- Because the file uses `select`, it can widen the configuration surface automatically; mistakes here propagate into driver expectations at boot.

## Test/build signals
- Successful enablement should cause `platform.o` to build and make HSDK-specific clock/reset support visible in the image.
