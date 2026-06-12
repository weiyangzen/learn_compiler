# Research: sources/linux/arch/mips/loongson2ef/common/uart_base.c

## Purpose
- Chooses the raw and uncached UART base address used for early printk and later serial device registration.

## Important APIs/Data Structures
- Global `loongson_uart_base` and `_loongson_uart_base` are exported for other code paths.
- `prom_init_loongson_uart_base()` switches on `mips_machtype` to choose either southbridge PIO UARTs or the CPU-provided LPC UART, then calls `setup_8250_early_printk_port()`.

## Control Flow
- Machine-type selection drives a small switch; all paths finish by computing the uncached alias and arming early printk.

## Dependencies
- Depends on machine detection from `machtype.c` and constant address definitions from `loongson.h`.

## Integration Points
- Feeds both early console setup during `prom_init()` and later serial platform-device registration in `serial.c`.

## Risks
- If a board is misdetected, the kernel loses early console visibility and may appear to hang even when still running.

## Test/Build Signals
- The key runtime signal is working early printk before the full serial8250 driver binds.
