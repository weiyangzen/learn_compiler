# Research: sources/linux/drivers/bluetooth/hci_bcm.c

## Purpose
`hci_bcm.c` implements the Broadcom UART HCI transport driver used for classic platform-device and serdev-attached Broadcom/Cypress/Infineon Bluetooth controllers. It handles GPIO and clock/regulator power sequencing, Broadcom-specific baud-rate and sleep-mode vendor commands, firmware/bootstrap via `btbcm`, and optional runtime/system power management via HOST_WAKE / BT_WAKE signaling.

## Important APIs/data structures
- `struct bcm_device_data` carries per-chip policy knobs such as `no_early_set_baudrate`, `drive_rts_on_open`, `no_uart_clock_set`, and speed limits.
- `struct bcm_device` is the persistent hardware-resource object: GPIOs, clocks, regulators, IRQ, baud-rate targets, suspend state, optional ACPI methods, and the embedded `serdev_hu`.
- `struct bcm_data` is the per-open protocol state with `rx_skb`, `txq`, and a backpointer to `bcm_device`.
- `bcm_set_baudrate()` sends Broadcom vendor opcodes `0xfc45` and `0xfc18` to switch controller clock/baud.
- `bcm_gpio_set_power()` performs the power-on/off sequence across regulators, clocks, shutdown/reset, and wake GPIOs.
- `bcm_setup()` binds HCI callbacks (`set_diag`, `set_bdaddr`) and delegates firmware/bootstrap work to `btbcm_initialize()` / `btbcm_finalize()`.
- `bcm_recv()` uses `h4_recv_buf()` with Broadcom-specific packet descriptors for normal HCI packets plus diag/null/type49/type52 packets.

## Control flow
- Probe path splits in two:
  - `bcm_probe()` handles ACPI/platform-device instances, parses ACPI/DT resources, records the device on `bcm_device_list`, and powers the controller down.
  - `bcm_serdev_probe()` builds a `bcm_device` directly on the serdev node, applies OF/ACPI match data, and registers it through `hci_uart_register_device()`.
- Open path:
  - `bcm_open()` allocates `bcm_data`, finds the matching `bcm_device`, configures initial flow-control behavior, chooses init/oper speeds, and powers the chip on.
- Setup path:
  - `bcm_setup()` runs `btbcm_initialize()`, optionally resets host baud to init speed, sends Broadcom baud-rate change, optionally writes PCM routing params, finalizes via `btbcm_finalize()`, enables BDADDR property quirk when needed, then installs IRQ/runtime-PM sleep handling.
- TX/RX path:
  - `bcm_enqueue()` prepends H4 packet type and queues frames.
  - `bcm_dequeue()` wraps dequeue with runtime-PM get/put.
  - `bcm_recv()` reassembles H4 packets and bumps autosuspend when a full frame arrives.
- Close path:
  - `bcm_close()` removes wake IRQ/runtime-PM state, powers the device down, and frees protocol queues.
- PM path:
  - `bcm_suspend_device()` disables controller wake, optionally asserts flow control first, then delays 15 ms.
  - `bcm_resume_device()` reasserts device wake, delays 15 ms, then reenables host flow.
  - System sleep hooks wrap those helpers and toggle `enable_irq_wake()` when HOST_WAKE is usable.

## Dependencies
- Bluetooth core: `hci_core`, `hci_uart`, `h4_recv_buf`, `hci_recv_frame`, `hci_recv_diag`.
- Broadcom helpers: `btbcm_initialize`, `btbcm_finalize`, `btbcm_set_bdaddr`, PCM helper routines from `btbcm.h`.
- Linux subsystems: GPIO, clk, regulators, PM runtime, serdev, ACPI, DT/OF, DMI, interrupts.
- ACPI Apple-specific wake/power methods (`BTLP`, `BTPU`, `BTPD`) are supported when present.

## Integration points
- Registers as HCI UART protocol `HCI_UART_BCM` via `bcm_proto`.
- Registers both a `platform_driver` (`hci_bcm`) and a `serdev_device_driver` (`hci_uart_bcm`).
- Exposes `set_diag` and `set_bdaddr` into the HCI device.
- Uses device match data from large ACPI/OF tables to specialize behavior per controller family.
- Cooperates with `hci_ldisc.c` or `hci_serdev` for lifecycle, speed changes, and packet I/O.

## Risks
- Power sequencing is heavily platform-specific; wrong GPIO polarity, missing clocks, or bad ACPI GPIO ordering can leave the chip stuck or unstable.
- Runtime-PM depends on correct IRQ polarity and wake wiring; the file contains DMI quirks because firmware tables are often wrong.
- The baud-rate path mixes host UART and controller VSC changes; failures in the middle can desynchronize host/controller speeds.
- Suspend logic temporarily disables flow control and wake lines; races with device removal or missing wake IRQs could cause lost traffic.
- `bcm_device_list` matching for tty-based setups depends on parent-device relationships, which is fragile across platform descriptions.

## Test/build signals
- Build signals:
  - Compile-time split across `CONFIG_PM`, `CONFIG_PM_SLEEP`, `CONFIG_ACPI`, and `CONFIG_OF`.
  - Module registration covers both platform and serdev entry points plus `hci_uart_register_proto()`.
- Runtime signals:
  - Successful `btbcm_initialize()` / `btbcm_finalize()` indicates firmware/bootstrap success.
  - Logs around `Set Controller UART speed`, `Sleep VSC succeeded`, and IRQ setup are key bring-up indicators.
  - `pm_runtime` autosuspend behavior and HOST_WAKE IRQ activity are the main validation signals for low-power integration.
