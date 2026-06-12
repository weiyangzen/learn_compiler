# Research: sources/linux/arch/alpha/kernel/sys_cabriolet.c

## Purpose
This file implements machine-vector support for the Cabriolet-derived Alpha boards, notably LX164 and PC164 families. It handles board-specific interrupt routing, PCI slot-to-IRQ mapping, and some legacy Super I/O enablement during platform PCI initialization.

## Important APIs/Data Structures
`cabriolet_irq_type` is the custom `irq_chip` used for the board’s external interrupt lines. Core functions are `cabriolet_update_irq_hw()`, `cabriolet_enable_irq()`, `cabriolet_disable_irq()`, `cabriolet_device_interrupt()`, `common_init_irq()`, `cabriolet_init_irq()`, `pc164_init_irq()`, `eb66p_map_irq()`, `cabriolet_map_irq()`, `alphapc164_map_irq()`, `cabriolet_enable_ide()`, `cia_cab_init_pci()`, and `alphapc164_init_pci()`.

The file registers two machine vectors: `lx164_mv` and `pc164_mv`, with aliases `lx164` and `pc164`.

## Control Flow
Platform boot selects one of the machine vectors defined here. IRQ initialization flows through `common_init_irq()`, which sets up ISA IRQs, chooses SRM-backed or direct device-interrupt handling, initializes the board’s interrupt mask ports, assigns Linux IRQ descriptors for lines 16-34, and registers the ISA cascade interrupt.

External interrupts enter `cabriolet_device_interrupt()`, which reads three summary ports, walks active bits, and dispatches either the ISA cascade or the corresponding Linux IRQ. PC164 boards use a specialized SRM device-interrupt wrapper and init path.

During PCI initialization, the vector calls either `cia_cab_init_pci()` or `alphapc164_init_pci()`. The latter includes `SMC93x_Init()`, tying this platform file directly to legacy Super I/O setup. Slot/pin routing is performed by one of the `*_map_irq()` helpers.

## Dependencies
This file depends on CIA/PYXIS chipset setup, Alpha IRQ infrastructure, ISA DMA initialization, the SMC37c93x initialization code, and machine-vector macros. It also touches the `pc873xx` helper header.

## Integration Points
It integrates with `setup.c` machine-vector selection, generic Linux IRQ setup, PCI core IRQ mapping, and board-specific legacy peripheral enablement through `SMC93x_Init()`.

## Risks
Board IRQ wiring is encoded in hardwired tables and port accesses, so any mismatch with actual hardware revisions will break interrupt delivery. The coupling to SMC Super I/O initialization also means platform bring-up spans both PCI and legacy peripheral configuration in one board file.

## Test/Build Signals
Relevant signals are successful boot on LX164/PC164 boards, correct PCI device IRQ routing, functioning ISA cascade interrupts, and expected availability of serial/legacy peripherals after `SMC93x_Init()`. Build-time registration of both machine vectors is another clear signal.
