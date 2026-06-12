# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7763.c

## Purpose
Defines SH7763 platform devices, early boot devices, a broad interrupt-controller description, and selectable external interrupt pin modes for IRQ versus IRL operation.

## Important APIs/Data Structures
- Device descriptors cover `scif0-2`, `tmu0-1`, RTC, OHCI USB host, and USB function.
- `sh7763_devices[]` and `sh7763_early_devices[]` split normal and early registration.
- `vectors[]`, `groups[]`, `mask_registers[]`, and `prio_registers[]` define the internal interrupt layout.
- Separate descriptors (`intc_irq_desc`, `intc_irl7654_desc`, `intc_irl3210_desc`) handle external IRQ or IRL pin banks.

## Control Flow
`plat_early_device_setup()` exposes the early serial/timer devices. `sh7763_devices_setup()` registers the full device list at `arch_initcall` time. `plat_irq_setup()` initially masks IRQ and IRL lines and installs the main SoC interrupt descriptor. `plat_irq_setup_pins(mode)` later switches the external pins into IRQ or one of two IRL banks, optionally registering the appropriate masking descriptor for controller-managed IRL operation.

## Dependencies
Uses SH serial, timer, RTC, USB, and interrupt-controller frameworks, plus generic platform-device support.

## Integration Points
Integrates with `sh-sci`, `sh-tmu`, `sh-rtc`, OHCI, USB function support, and the SH INTC core. Board code chooses the external interrupt mode through `plat_irq_setup_pins()`.

## Risks
The same `irl_vectors[]` table is reused for both IRL3210 and IRL7654 descriptors, so correctness depends on the mask-register selection matching the actual wiring. Resource or vector mistakes would affect fundamental boot peripherals because this file covers early serial and timers as well as interrupts.

## Test/Build Signals
Build signal is successful SH7763 platform compilation. Runtime signals are early console/timer availability, working USB host/function registration, and correct external interrupt behavior in the board-selected mode.
