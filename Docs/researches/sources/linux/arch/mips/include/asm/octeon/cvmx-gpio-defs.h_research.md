# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-gpio-defs.h

## Purpose
Defines the Octeon GPIO controller CSR map and bitfield unions. The file covers pin direction, interrupt filtering, debug exposure, clock generation, multicast behavior, and extended pin configuration.

## Important APIs/Data Structures
- Top-level CSR macros such as `CVMX_GPIO_BIT_CFGX`, `CVMX_GPIO_BOOT_ENA`, `CVMX_GPIO_CLK_GENX`, `CVMX_GPIO_CLK_QLMX`, `CVMX_GPIO_INT_CLR`, `CVMX_GPIO_PIN_ENA`, `CVMX_GPIO_RX_DAT`, `CVMX_GPIO_TX_SET`, `CVMX_GPIO_TX_CLR`, and `CVMX_GPIO_XBIT_CFGX`.
- `union cvmx_gpio_bit_cfgx` is the main per-pin control structure and includes model-specific views like `cn30xx` and `cn52xx`.
- Clock and board-strapping unions such as `cvmx_gpio_clk_genx`, `cvmx_gpio_clk_qlmx`, and `cvmx_gpio_boot_ena` expose how GPIO also fronts reference-clock and boot-enable wiring.

## Control Flow
There is no executable flow in the header. Consumers choose a register family, read or write the associated CSR, and use the unions to set direction, filters, interrupt type, clock source, or debug routing. The presence of model-specific union variants means call sites typically branch on chip model before selecting the proper field interpretation.

## Dependencies
- Depends on the global Octeon CSR address scheme through `CVMX_ADD_IO_SEG`.
- Depends on consistent endianness handling because nearly every union has alternate big-endian and little-endian field order.
- Integrators need the surrounding GPIO, interrupt, and clock code to provide policy; this file only provides the raw contract.

## Integration Points
- Board-support code uses these definitions for muxing pins, enabling outputs, and reading strap or input state.
- Interrupt setup uses the per-pin configuration and clear/status registers.
- QLM and Synce-related clock selection fields tie the GPIO block into broader SerDes and timing configuration flows.

## Risks
- Several unions expose different layouts for different SoC families, so using the generic view on an older or narrower chip can silently write unrelated bits.
- GPIO clocks, interrupts, and outputs share register space, which raises the chance of clobbering a neighboring function during a read-modify-write sequence.
- The address macros fold indices, so invalid pin numbers can alias onto valid hardware rather than failing obviously.

## Test/Build Signals
- Include-time breakage is minimal; this file mainly fails at runtime when pin direction, interrupt polarity, or clock routing behaves unexpectedly.
- Useful signals include incorrect GPIO readback, missing interrupts, miswired LED or control pins, and board-clock anomalies after pin configuration changes.
