# Research: sources/linux/drivers/gpio/gpio-mlxbf2.c

## Purpose
This platform driver supports NVIDIA BlueField-2 YU GPIO blocks. It exposes each block as a generic MMIO GPIO chip, implements locked direction changes using the shared `YU_ARM_GPIO_LOCK` register, and optionally handles edge interrupts through a shared parent IRQ.

## Important APIs/Data Structures
`struct mlxbf2_gpio_context` stores a `gpio_generic_chip`, the block MMIO base, device pointer, and PM save pointer. `struct mlxbf2_gpio_param` tracks the shared lock register mapping and mutex. The file defines mode, data, set/clear, cause, event-enable, and lock register constants.

## Control Flow
`mlxbf2_gpio_probe()` maps the GPIO block, maps the shared lock resource on first use, reads optional `npins`, initializes generic get/set/clear accessors, overrides direction callbacks, optionally wires a gpiolib irqchip and directly requests a shared parent IRQ, then registers the gpiochip. Direction input/output acquire the global hardware lock plus the generic chip lock, update mode clear/set registers, and release the lock. IRQ enable clears stale cause and sets event enable; disable clears event enable. The parent handler reads cause/event status, clears pending bits, and dispatches child IRQs.

## Dependencies
The driver depends on platform/ACPI binding `MLNXBF22`, gpiolib generic MMIO, IRQ support, a fixed physical `YU_ARM_GPIO_LOCK` resource, and PM sleep ops. It uses a global mutex to serialize lock register mapping and lock ownership across blocks.

## Integration Points
Firmware can provide `npins` for blocks smaller than 32 lines. Interrupt support is optional; when a platform IRQ exists, the child IRQ domain uses `handle_simple_irq` and the driver owns the shared parent request. The gpio chip remains dynamic-base and named from the ACPI/platform device.

## Risks
`csave_regs` is a pointer but is not allocated in probe before suspend/resume dereference, which is a clear PM-path hazard in this source. Direction changes fail with `-EINVAL` if the hardware lock is already active. IRQ type setup only sets rise/fall bits and does not clear previously enabled opposite-edge bits when changing type, so stale trigger configuration is possible. The fixed lock resource may conflict if another driver maps it independently.

## Test/Build Signals
Build with ACPI, GPIO_GENERIC, and IRQ support. Runtime checks include successful mapping of the lock resource, GPIO registration for each block, direction writes under hardware lock, optional shared IRQ delivery, and PM testing if the `csave_regs` allocation issue is addressed.
