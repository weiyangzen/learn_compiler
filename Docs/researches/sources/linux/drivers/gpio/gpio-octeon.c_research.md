# Research: sources/linux/drivers/gpio/gpio-octeon.c

## Purpose
This is a compact GPIO driver for Cavium OCTEON GPIO hardware, exposing 20 memory-mapped lines with basic input/output operations and no interrupt support.

## Important APIs/Data Structures
`struct octeon_gpio` contains the registered `gpio_chip` and a CSR base address. Register offsets include `RX_DAT`, `TX_SET`, `TX_CLEAR`, and per-bit configuration registers computed by `bit_cfg_reg()`. Hardware access uses OCTEON CSR helpers `cvmx_read_csr()` and `cvmx_write_csr()`.

## Control Flow
Probe allocates state, maps the platform resource, stores the mapped base as a 64-bit CSR address, initializes a fixed-base gpiochip with 20 lines, and registers it. Direction input clears the per-line configuration register. Direction output first writes the requested value, then programs `tx_oe` in the bit config register. Set operations use separate set/clear registers.

## Dependencies
The driver depends on OCTEON architecture headers, platform device MMIO resources, and the GPIO core. It is matched by `cavium,octeon-3860-gpio`.

## Integration Points
It registers as a platform driver named `octeon_gpio` and uses a fixed GPIO base of 0, which may matter for legacy board code. It also stores the gpiochip in `pdev->dev.platform_data`.

## Risks
The driver assumes 20 lines and fixed register layout. The cast from `void __iomem *` to `u64` reflects OCTEON CSR addressing assumptions and is not portable outside that architecture. There is no locking around CSR operations, relying on hardware set/clear semantics and simple per-register writes.

## Test/Build Signals
Build requires OCTEON-specific headers and GPIO support. Runtime signals include successful platform resource mapping, `OCTEON GPIO driver probed.`, correct input/output direction changes, and set/clear behavior on all 20 GPIO lines.
