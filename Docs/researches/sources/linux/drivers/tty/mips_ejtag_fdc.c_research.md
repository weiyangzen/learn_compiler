# Research: sources/linux/drivers/tty/mips_ejtag_fdc.c

## Purpose

`mips_ejtag_fdc.c` implements a MIPS EJTAG Fast Debug Channel tty driver, console/early console support, and optional KGDB transport. It exposes up to 16 per-CPU FDC channels as raw tty ports, encodes byte streams into FDC words for hardware transmit registers, decodes received words, and supports interrupt or polling driven receive/transmit service.

## Important APIs/Data Structures

- Register macros describe the FDC access, configuration, status, RX, and per-channel TX registers.
- `NUM_TTY_CHANNELS` is 16 and `CONSOLE_CHANNEL` defaults to channel 1.
- `struct mips_ejtag_fdc_tty_port` wraps a `tty_port`, RX lock/buffer, transmit ring state, spinlock, and completion used when draining on shutdown.
- `struct mips_ejtag_fdc_tty` owns the tty driver, per-channel ports, CPU binding, MMIO register base, FIFO sizing, total pending transmit bytes, waitqueue, writer kthread, IRQ/polling state, and optional magic-SysRq state.
- `struct fdc_word` is the compact encoded hardware word plus number of source bytes represented.
- `struct mips_ejtag_fdc_console` stores per-CPU MMIO bases and console registration state.
- Optional `kgdb_io` hooks use a configured FDC channel for polling KGDB I/O.

## Control Flow

Probe is performed through a `mips_cdmm_driver` for device type `0xfd`. `mips_ejtag_fdc_tty_probe()` allocates private state, maps CDMM resources, disables FDC interrupts, derives per-port transmit-buffer size from TX FIFO depth, allocates a tty driver, initializes all tty ports, records console register state, starts a CPU-bound writer kthread, then either requests a per-CPU shared IRQ or starts a pinned polling timer. It enables RX interrupts when IRQ mode is usable and finally registers the tty driver.

TTY open/close/hangup delegate to tty-port helpers. Port activation allocates the tty xmit buffer and an RX buffer; shutdown wakes the writer thread, waits for pending bytes to drain, nulls the RX buffer under raw spinlock so IRQ/timer receive paths skip it, then frees buffers.

TTY writes copy user data into the port xmit ring under `xmit_lock`, increment total pending bytes, and wake the writer kthread. `mips_ejtag_fdc_put()` waits for pending data and FIFO space, selects ports round-robin, and calls `mips_ejtag_fdc_put_chan()` to encode up to four bytes and write a channel TX register. Hardware RX/TX events enter `mips_ejtag_fdc_handle()` through either `mips_ejtag_fdc_isr()` or `mips_ejtag_fdc_tty_timer()`. The handler drains RX words into tty flip buffers, handles magic SysRq sequences, disables TX interrupts once FIFO space is available, and wakes the writer.

CPU hotplug callbacks stop interrupts/timer and kthread on CPU down, then re-enable service and restart the CPU-bound kthread on CPU up. Console and early-console paths write directly to FDC registers, and optional KGDB paths poll a configured channel.

## Dependencies

- MIPS CDMM device framework, MIPS coprocessor cause register helpers, and per-CPU interrupt behavior.
- Linux tty core, tty ports, flip buffers, console, early console, kthreads, timers, waitqueues, completions, and raw spinlocks.
- Optional `CONFIG_MAGIC_SYSRQ` and `CONFIG_MIPS_EJTAG_FDC_KGDB` behavior.
- MMIO access via `__raw_readl()`/`__raw_writel()`.

## Integration Points

- Registers as a built-in MIPS CDMM driver using `builtin_mips_cdmm_driver()`.
- Provides a tty driver named per CPU, such as `ttyFDC0c*`, with 16 channels.
- Console code binds CPU 0's tty driver for console device lookup and uses `mips_cdmm_early_probe()` for early output.
- KGDB integration registers `kgdbfdc` as an early initcall when enabled.

## Risks

- IRQ handling intentionally uses raw spinlocks and `IRQF_NO_THREAD` because the FDC interrupt is not individually maskable; converting locks or IRQ mode would need RT-kernel care.
- The interrupt path ignores events on CPUs other than the owning CPU, so CPU binding is fundamental to correctness.
- Shutdown waits for transmit completion; if hardware stops draining, close/shutdown can block.
- Console and tty paths can race for the same TX FIFO; `mips_ejtag_fdc_put_chan()` explicitly rechecks FIFO fullness after disabling local IRQs.
- Optional KGDB write waits in a busy loop for FIFO space, appropriate for debugger paths but risky if hardware is absent or wedged.

## Test/Build Signals

- Build signals depend on MIPS CDMM and optional console/KGDB configuration.
- Runtime probe should log/register a tty driver per FDC-capable CPU and either request an IRQ or report polling mode.
- Functional tests should cover encoded/decoded byte lengths, tty write-room/chars-in-buffer accounting, RX delivery from multiple channels, CPU hotplug down/up, console output, and KGDB channel polling when configured.
