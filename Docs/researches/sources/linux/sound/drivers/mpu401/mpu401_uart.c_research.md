# Research: sources/linux/sound/drivers/mpu401/mpu401_uart.c

## Purpose

`mpu401_uart.c` implements the reusable ALSA MPU-401 UART rawmidi engine. It handles low-level port or MMIO access, command/reset sequencing, interrupt or timer-driven input/output polling, rawmidi stream callbacks, resource allocation, and exported helper creation for MPU-401-compatible drivers.

## Important APIs/Data Structures

- `struct snd_mpu401` is allocated here and stores rawmidi pointer, locks, mode bits, hardware type, port/control-port addresses, IRQ, I/O resource, access callbacks, timer state, and optional open/close hooks.
- Exported interrupt handlers are `snd_mpu401_uart_interrupt()` and `snd_mpu401_uart_interrupt_tx()`.
- Exported constructor is `snd_mpu401_uart_new()`.
- Low-level access functions support I/O ports (`inb`/`outb`) and MMIO (`readb`/`writeb`).
- Rawmidi ops are installed separately for input and output: open, close, and trigger callbacks.

## Control Flow

`snd_mpu401_uart_new()` creates a rawmidi device, allocates `struct snd_mpu401`, reserves I/O ports unless the hardware is integrated, selects port or MMIO accessors, computes data/control ports, requests IRQ when provided, enables timer polling when no IRQ/hook is available, sets rawmidi names and info flags, and installs rawmidi ops.

Opening input or output invokes optional hardware hooks and resets/enters UART mode if the opposite stream is not already open. Closing clears mode bits, resets the device when the last stream closes, and calls optional close hooks.

Input trigger flushes initial FIFO bytes, optionally starts the polling timer, and reads available input under `input_lock`. Output trigger marks output active, starts the polling timer when no transmit IRQ exists, and writes pending rawmidi bytes under `output_lock`. The timer callback re-arms itself and runs the shared interrupt worker, allowing polling for input and output.

The shared interrupt path reads input bytes when input is enabled or clears RX otherwise. If there is no transmit IRQ, input interrupts opportunistically drive output as well. Output writes peek one byte at a time, waits for hardware readiness, writes to the data port, and acknowledges transmitted rawmidi bytes.

## Dependencies

- ALSA core, rawmidi, and MPU-401 definitions from `<sound/core.h>` and `<sound/mpu401.h>`.
- Kernel I/O port/MMIO, IRQ, timer, delay, resource, spinlock, and module infrastructure.
- Hardware constants such as `MPU401C()`, `MPU401D()`, `MPU401_RX_EMPTY`, `MPU401_TX_FULL`, `MPU401_RESET`, and `MPU401_ENTER_UART` come from the MPU-401 header.

## Integration Points

- `mpu401.c` uses `snd_mpu401_uart_new()` for the generic driver.
- Other ALSA card drivers can reuse this helper for integrated MPU-401-compatible ports and provide custom open/close or IRQ hook behavior through `struct snd_mpu401` fields.
- ALSA rawmidi clients interact through standard MIDI input/output device files.
- Exported interrupt handlers can be used by drivers with separate input and transmit IRQ arrangements.

## Risks

- MPU-401 UART mode has limited or absent transmit interrupts, so polling can cause poor performance or latency.
- Command ACK waits and status polling rely on bounded loops; problematic hardware can trigger reset/open failures.
- Resource cleanup must free IRQs and release I/O regions through rawmidi private-free paths.
- Timer add/remove uses bit flags for input and output polling; mismatched trigger transitions can leave polling active or stop it too early.
- Output readiness is checked twice for hardware that toggles busy after writes, but FIFO behavior varies across compatible devices.

## Test/Build Signals

- Build with `CONFIG_SND_MPU401_UART` should export the constructor and interrupt helpers.
- Runtime tests should cover IRQ-driven operation, polling-only operation, input/output open and close ordering, trigger on/off, reset failures, and rawmidi byte transfer.
- Hardware or emulation tests should validate port reservation, MMIO access mode, no-ACK hardware flags, integrated-resource mode, and unload cleanup.
