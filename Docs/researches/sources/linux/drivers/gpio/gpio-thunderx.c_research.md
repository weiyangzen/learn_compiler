# Research: sources/linux/drivers/gpio/gpio-thunderx.c

## Purpose
This PCI driver exposes Cavium ThunderX/OCTEON-TX GPIO lines and maps each line to an MSI-X-backed interrupt. It supports GPIO direction/value operations, open-drain emulation quirks, debounce/glitch filter configuration, batched output writes, and hierarchical IRQ integration.

## Important APIs/Data Structures
`struct thunderx_gpio` stores the gpiochip, MMIO base, MSI-X entries, per-line metadata, raw lock, invert/open-drain masks, and base MSI entry. `struct thunderx_line` tracks the parent controller, line number, and filter bits. Register helper functions compute per-line bit config and interrupt register offsets.

## Control Flow
Probe enables the PCI device, maps BAR0, determines line count and base MSI from `GPIO_CONST` or CN88XX fallback, allocates per-line MSI-X and line arrays, preserves existing filter/invert/open-drain state, enables MSI-X, configures the gpiochip and irqchip, registers the gpiochip, then pushes each MSI-X vector into the GPIO IRQ domain. GPIO direction and config writes update `GPIO_BIT_CFG`; set/clear writes target banked TX registers. IRQ type setup programs level or edge mode and may invert the pin for low/falling semantics.

## Dependencies
It depends on PCI managed resource APIs, MSI-X, gpiolib, hierarchical IRQ domains, raw spinlocks, pinconf parameters, and 64-bit MMIO accessors.

## Integration Points
The driver binds to Cavium PCI device `0xA00A`. Child IRQs are parented to the MSI domain behind the allocated MSI-X vectors.

## Risks
Open-drain mode inverts the signal and is compensated in software, increasing risk when direction and config changes race. `set_multiple()` iterates through `chip->ngpio / 64` inclusively, so boundary behavior should be reviewed for exact multiples of 64. Non-GPIO muxed pins are allowed to register but reject request/use later.

## Test/Build Signals
Build requires PCI, MSI, and gpiolib IRQ support. Runtime validation should cover CN88XX fallback, MSI-X allocation for every line, non-GPIO pin rejection, open-drain/push-pull transitions, debounce limits, and edge/level interrupt behavior.
