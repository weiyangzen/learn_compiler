# Research: sources/linux/drivers/gpio/gpio-mlxbf.c

## Purpose
This platform driver exposes the original Mellanox/NVIDIA BlueField GPIO block as a 54-line memory-mapped GPIO controller. It uses the generic GPIO MMIO helper and optionally saves pad/direction state across PM suspend.

## Important APIs/Data Structures
`struct mlxbf_gpio_state` embeds `struct gpio_generic_chip`, stores the mapped base address, and under `CONFIG_PM` stores `struct mlxbf_gpio_context_save_regs`. Register constants identify pin state, input and output direction, scratchpad, and four pad control words.

## Control Flow
`mlxbf_gpio_probe()` allocates state, maps the single platform resource, initializes a generic GPIO chip with 8-byte registers for data, output direction, and input direction, sets owner and `ngpio = 54`, registers the chip, and stores driver data. Suspend reads scratchpad, four pad control words, and direction registers. Resume writes the saved values back.

## Dependencies
The driver depends on platform resources, ACPI matching for `MLNXBF02`, gpiolib generic MMIO support, 64-bit MMIO accessors through the generic helper, and optional platform-driver PM callbacks.

## Integration Points
The GPIO chip is dynamically based and labeled by the device. Generic GPIO helper methods provide get/set/direction behavior from the configured data and direction registers. ACPI describes the platform device and resource.

## Risks
The PM context declares `pad_control[MLXBF_GPIO_NR]` but only uses entries 0 through 3, which is harmless but misleading. Probe maps only one MMIO resource and assumes all control registers are in that range. There is no IRQ support in this first-generation driver.

## Test/Build Signals
Build with ACPI platform devices and GPIO_GENERIC. Runtime validation is successful binding to `MLNXBF02`, registration of 54 GPIOs, correct direction/value behavior through the generic helper, and suspend/resume preservation of direction and pad control registers when PM is enabled.
