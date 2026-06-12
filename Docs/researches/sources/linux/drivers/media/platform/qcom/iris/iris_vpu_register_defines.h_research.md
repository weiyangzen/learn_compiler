# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu_register_defines.h

## Purpose
This header defines Iris VPU MMIO base offsets, register offsets, and bit masks used by the common hardware control code. It is a hardware register contract.

## Important APIs/Data Structures
There are no functions or structs. Important definitions include CPU/control/wrapper/AON base offsets, interrupt status and mask bits, host-to-Xtensa interrupt registers, low-power interconnect handshake registers, wrapper clock/reset registers, and power-collapse bits such as `REQ_POWER_DOWN_PREP`, `NOC_LPI_STATUS_DONE`, `MSK_SIGNAL_FROM_TENSILICA`, and `RESET_HIGH`.

## Control Flow
No control flow is present. These constants drive read/modify/write and polling sequences in Iris VPU power, interrupt, and boot code.

## Dependencies
The header depends on `BIT()` from kernel bitops. Consumers must provide an MMIO base pointer and add these offsets to that mapped address.

## Integration Points
`iris_vpu_common.c` uses these definitions for interrupt initialization/clearing, firmware boot, controller power-off handshakes, clock halting, and reset toggling. Any SoC-specific register-map difference must be reflected here or hidden behind platform hooks.

## Risks
Wrong offsets or bit definitions can hang the VPU, break IRQ handling, or corrupt unrelated MMIO blocks. The constants encode hardware layout and are difficult to validate without target silicon. Shared names between AON and wrapper LPI paths make copy/paste mistakes plausible.

## Test/Build Signals
Build coverage only catches missing macros. Real validation comes from booting Iris firmware, exercising IRQ delivery, runtime suspend/resume, watchdog handling, and power-collapse handshakes on each supported VPU generation.
