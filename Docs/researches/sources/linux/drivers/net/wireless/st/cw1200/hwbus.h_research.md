# Research: sources/linux/drivers/net/wireless/st/cw1200/hwbus.h

## Purpose
This header defines the hardware-bus abstraction used by CW1200 common code to operate over SDIO or SPI without embedding transport-specific logic.

## Important APIs/data structures
`struct hwbus_ops` contains callbacks for `hwbus_memcpy_fromio`, `hwbus_memcpy_toio`, `lock`, `unlock`, `align_size`, and `power_mgmt`. `struct hwbus_priv` is opaque to the core and implemented by each bus frontend. The header also declares `cw1200_irq_handler` and `__cw1200_irq_enable`.

## Control flow
Core code calls `lock` and `unlock` around register and interrupt operations, delegates raw I/O through the memcpy callbacks, asks the bus to align transfer sizes, and calls `power_mgmt` for suspend IRQ wake handling. IRQ handlers in the bus layer call back into `cw1200_irq_handler`.

## Dependencies
The header depends conceptually on `struct cw1200_common` from `cw1200.h`, though it does not include it. Implementations live in `cw1200_sdio.c`, `cw1200_spi.c`, and `hwio.c`.

## Integration points
`cw1200_core_probe` receives a `hwbus_ops` table and `hwbus_priv` pointer from the bus module and stores them in `struct cw1200_common`. All HWIO and BH paths use these callbacks.

## Risks
`__cw1200_irq_enable` must be called with the bus lock held. Violating that contract can race IRQ delivery with register writes. Bus implementations must provide sleep-safe locking for contexts that may sleep and must align sizes according to transport constraints.

## Test/build signals
Build signals are matching callback signatures in SDIO/SPI code. Runtime signals are correct register access, no lock inversions, working interrupt enable/disable, and suspend/resume IRQ wake behavior.
