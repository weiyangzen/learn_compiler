# Research: sources/linux/drivers/bus/da8xx-mstpri.c
## Purpose
This file programs board-specific master-priority settings for TI DA8xx SoCs. Its current scope is narrow: it exists to adjust the memory-bus priorities on boards like the DA850 LCDK so peripherals such as the LCD controller meet throughput needs that the hardware defaults do not satisfy.

## Important APIs/Data Structures
`struct da8xx_mstpri_descr` describes where each master's priority field lives within the MSTPRI register block. `da8xx_mstpri_priority_list[]` maps logical masters like `DA8XX_MSTPRI_LCDC` or `DA8XX_MSTPRI_EDMA30TC0` to register offsets, shifts, and masks.

`struct da8xx_mstpri_priority` represents one desired value, and `struct da8xx_mstpri_board_priorities` groups those values per board-compatible string. The current board table is `da8xx_mstpri_board_confs[]`, with `da850_lcdk_priorities[]` as the only built-in policy.

## Control Flow
`da8xx_mstpri_probe()` maps the MSTPRI register resource, asks `da8xx_mstpri_get_board_prio()` whether the running machine matches one of the hardcoded board profiles, and then iterates over that profile's priority overrides. For each override it bounds-checks the register offset, reads the current register value, clears the target field, inserts the new priority bits, and writes the updated value back.

There is no dynamic control path after probe. The driver is effectively a one-shot policy applicator executed during platform bring-up.

## Dependencies
The file depends on OF machine compatibility matching, platform resources, and raw MMIO accessors. It intentionally does not depend on a broader QoS or sysfs framework; the top comment notes that Linux lacks a settled abstraction for this kind of performance knob, so the policy is encoded directly in source.

## Integration Points
The driver binds to `"ti,da850-mstpri"` and only activates meaningfully on boards whose machine compatibility matches one of the entries in `da8xx_mstpri_board_confs[]`. Its main downstream integration is indirect: it adjusts arbitration behavior for masters such as LCDC or EDMA so their own drivers operate reliably.

## Risks
The hardcoded board-policy model is simple but rigid. Adding new boards requires editing source, and a mistaken compatibility match or field value changes SoC-wide arbitration priorities without any runtime validation. Since the file tunes performance rather than basic discoverability, regressions may appear as subtle underflow/latency problems in other drivers rather than obvious probe failures.

## Test/Build Signals
Build signals are the OF match table and `module_platform_driver()` registration. Runtime failures are explicit when no board profile matches or the register block cannot be mapped. Functional success is mostly indirect: on supported boards, devices such as the LCDC should stop exhibiting throughput problems like FIFO underflows once the priorities are rewritten.
