# Research: sources/linux/drivers/platform/x86/barco-p50-gpio.c

## Purpose

`barco-p50-gpio.c` supports the Barco P50 board's EC-connected identify LED and identify button. It implements a two-line GPIO controller backed by an EC mailbox over legacy I/O ports, then instantiates standard `leds-gpio` and `gpio-keys-polled` platform devices through software nodes.

## Important APIs and Data Structures

- `struct p50_gpio` stores the `gpio_chip`, mailbox mutex, I/O port base, and child LED/key platform devices.
- `gpio_params` maps GPIO line offsets to EC mailbox parameters for the identify LED and button.
- `gpio_names` exposes line names `identify-led` and `identify-button`.
- Software nodes describe a GPIO provider, a `gpio-leds` child named `identify`, and a polled `gpio-keys` child that reports `KEY_VENDOR`.
- Low-level EC helpers (`p50_wait_ec()`, `p50_read_mbox_reg()`, `p50_write_mbox_reg()`, `p50_wait_mbox_idle()`, `p50_send_mbox_cmd()`) implement the mailbox protocol.
- GPIO callbacks implement direction, get, and set operations for the two EC-backed lines.

## Control Flow

Module init first checks DMI for vendor `Barco` and product family `P50`. On matching systems it registers the platform driver and creates a simple platform device with the EC I/O port resource at `0x299`.

Probe reserves the I/O region, allocates `p50_gpio`, initializes the mutex and `gpio_chip`, resets the EC mailbox by waiting for idle, writing the clear command, and waiting for idle again. It then registers the GPIO chip, registers the software-node group, creates a `leds-gpio` platform device bound to the LED software node, and creates a `gpio-keys-polled` platform device bound to the key software node.

Mailbox reads wait until the EC input buffer is clear, clear the output buffer with a data-port read, send a read command with the target mailbox register, wait for output-buffer-full, and read data. Mailbox writes wait for input-buffer-clear, write the command/register selector, wait again, and write the data byte. Full mailbox commands write data, parameter, then command, wait for firmware to clear the command, and read status.

GPIO `get` and `set` serialize mailbox access with the mutex. Reads send `P50_MBOX_CMD_READ_GPIO`, then read the mailbox data register. Writes send `P50_MBOX_CMD_WRITE_GPIO` with the requested value.

Remove unregisters child key and LED platform devices and unregisters the software nodes. Module exit unregisters the synthetic platform device and platform driver.

## Dependencies

The driver depends on DMI, legacy port I/O (`inb`/`outb`), platform devices, resource reservation, GPIO provider APIs, GPIO machine/property helpers, software nodes, LED and gpio-keys platform drivers, input event codes, mutexes, and sleepable polling.

## Integration Points

- DMI restricts the driver to Barco P50 systems.
- The GPIO provider is registered as a normal `gpio_chip`, so standard GPIO consumers can use the two lines.
- Software-node GPIO references connect the EC-backed GPIO chip to `leds-gpio` and `gpio-keys-polled`.
- Userspace sees a standard LED named through the gpio-leds device and a polled input key reporting `KEY_VENDOR`.

## Risks

- The EC protocol uses fixed legacy I/O ports and polling. Incorrect DMI matches or resource conflicts could interfere with unrelated hardware.
- Timeouts are fixed loops with `usleep_range()`. Slow firmware can produce `-ETIMEDOUT` and break LED/key access.
- GPIO offsets are assumed valid when indexing `gpio_params`; the gpio core normally bounds offsets by `ngpio`, but callback changes should preserve that assumption.
- `p50_gpio_get_direction()` contains an unreachable duplicate `return GPIO_LINE_DIRECTION_IN;` in the button case, a minor source-quality signal.
- The button is exposed through `gpio-keys-polled`, so responsiveness and power impact depend on the 100 ms poll interval.

## Test and Build Signals

- Build coverage needs DMI, GPIO, GPIO property/software-node support, LED GPIO, gpio-keys-polled, platform devices, and I/O port access.
- Runtime tests should verify DMI gating, I/O region reservation, mailbox reset, LED on/off writes, button reads, child platform-device creation, and clean removal.
- Diagnostic logs include EC wait timeouts, mailbox command failures with status/parameter/data, software-node registration errors, and child device registration errors.
