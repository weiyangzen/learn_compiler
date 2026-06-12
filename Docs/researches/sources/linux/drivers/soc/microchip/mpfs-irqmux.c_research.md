# Research: sources/linux/drivers/soc/microchip/mpfs-irqmux.c

## Purpose
This driver programs the PolarFire SoC GPIO interrupt mux that maps GPIO controller lines to shared PLIC interrupt inputs. It derives the mux register value from the device tree `interrupt-map`.

## Important APIs/Data Structures
The file defines mux layout constants, including `MPFS_IRQMUX_CR`, child line count, direct interrupt range, and non-direct boundary. `mpfs_irqmux_is_direct_mode()` validates parent interrupt specifiers and classifies direct versus non-direct mode. `mpfs_irqmux_probe()` uses bitmaps to detect duplicate child and direct parent mappings and writes the final value through a syscon regmap.

## Control Flow
Probe obtains the parent syscon regmap, validates `#interrupt-cells = <1>` and `#address-cells = <0>`, initializes an interrupt-map parser, and iterates every map item. For each item it validates the parent line, computes child controller/GPIO indexes, checks duplicates, skips lines that do not require mux bits, and sets bits for non-direct GPIO0/GPIO1 selections. It then reads the old control register, writes the synthesized value to `MPFS_IRQMUX_CR`, and logs if firmware settings were overwritten.

## Dependencies
The driver depends on OF interrupt-map parsing, syscon/regmap, bitmap helpers, and a parent device whose OF node can be converted to a regmap. Kconfig selects regmap and MMIO regmap for this bool driver.

## Integration Points
It integrates between GPIO controllers, the PLIC interrupt parent, and the PolarFire system controller/syscon register block. The device tree binding must provide the complete interrupt map expected by the code, including the 70 GPIO lines described in comments.

## Risks
Bad `interrupt-map` entries cause probe failure and leave firmware mux settings intact. Duplicate child lines or duplicate direct parent lines are rejected. The register synthesis relies on the documented fixed mux layout; an SoC variant with different wiring would need new constants or compatible data.

## Test/Build Signals
Build with `CONFIG_POLARFIRE_SOC_IRQ_MUX=y`. Runtime tests should cover valid and invalid device-tree maps, check the `firmware mux setting ... overwritten` log only when expected, and confirm GPIO interrupts from all three controllers reach the intended PLIC lines.
