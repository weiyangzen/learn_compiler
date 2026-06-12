# Research: sources/linux/arch/sh/kernel/cpu/sh3/setup-sh7705.c

## Purpose
This file defines SH7705 platform-device registration and interrupt-controller setup, covering two SCIF ports, RTC, TMU0, and the subtype-specific INTC descriptor.

## Important APIs/data structures
- `vectors` and `prio_registers`: SH7705 interrupt-controller mapping.
- `scif0_device`, `scif1_device`, `rtc_device`, `tmu0_device`: platform devices with resources and per-device platform data.
- `sh770x_sci_port_ops`: attached to the serial platform data for pin setup.
- `intc_desc`: `DECLARE_INTC_DESC("sh7705", ...)` output.

## Control flow
- Static tables define IRQ source mapping and priorities.
- `sh7705_devices_setup()` registers all normal platform devices at `arch_initcall()` time.
- `plat_early_device_setup()` publishes the same device subset for early use.
- `plat_irq_setup()` registers the SH7705 interrupt controller.

## Dependencies
- Platform bus, SH serial/timer/RTC frameworks, and shared SH770x serial pin ops.
- SH interrupt-controller registration helpers.
- Hard-coded SH7705 resource and vector layout.

## Integration points
- SCI, RTC, and TMU drivers bind to the devices declared here.
- Early serial/timer users depend on the early-device array.
- The IRQ core consumes `intc_desc` before device interrupts start firing.

## Risks
- Shared serial pin ops hide subtype-specific pin assumptions in another file.
- Static resource duplication leaves room for copy/paste mistakes across similar setup files.
- Any mismatch between IRQ table and hardware will impact timer or serial functionality early in boot.

## Test/build signals
- Build signal is correct SH7705-only object selection and compilation.
- Boot signals include early serial output, RTC/TMU probing, and working interrupts.
- Regressions would likely appear as missing `sh-sci` probes or dead timer interrupts.

