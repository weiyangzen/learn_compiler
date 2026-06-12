# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_venus_io.h

## Purpose
`hfi_venus_io.h` defines memory-mapped register offsets, bit masks, and shifts used by the Venus HFI transport and power-management code. It is the register map contract for CPU control/status, interrupt control, wrapper power state, VBIF AXI halt, v4 codec power domains, v6 wrapper/TZ/AON blocks, and firmware shared-memory addresses.

## Important APIs/Data Structures
The file contains macros rather than functions. Major register groups are `VBIF_*` for AXI halt, `CPU_CS_*` for firmware CPU control/status and queue/SFR addresses, `CPU_IC_*` for host-to-ARM soft interrupts, `WRAPPER_*` for interrupt/power/reset/hardware-version registers, v4 `WRAPPER_VCODEC*_MMCC_*` registers, v6 `WRAPPER_CORE_*` and TZ reset/status registers, and AON low-power interface registers.

## Control Flow
There is no executable flow. Runtime users combine `core` MMIO base pointers with these offsets, use masks to read status bits, write control bits for boot, interrupt clear, power collapse, low-power entry/exit, and reset, and poll acknowledgement bits with timeouts.

## Dependencies
This header requires Linux `BIT()` macro availability through includers. It is consumed by files that already have MMIO accessors such as `readl()` and `writel()`.

## Integration Points
`hfi_venus.c` uses these definitions for firmware boot, queue address programming, interrupts, AXI halt, suspend, and hardware version reads. `pm_helpers.c` uses wrapper power, reset, and codec power-control registers for v3/v4/v6 power sequencing.

## Risks
Incorrect offsets or masks can prevent firmware boot, lose interrupts, fail power collapse, or leave AXI transactions active during power-off. Variant-specific masks differ for v4-lite, v6, Iris2/Iris2.1, and AR50-lite paths, so shared-looking registers cannot be used blindly across platforms. Timeout values affect whether a slow hardware transition is treated as failure.

## Test/Build Signals
Build signals are simple macro availability to transport and PM code. Runtime signals include successful firmware init status, interrupt delivery and clear, AXI halt acknowledgement, PC-ready/idle status during suspend, and correct hardware-version logging. Repeated timeouts in boot, halt, or codec power transitions indicate register-map or variant-selection problems.
