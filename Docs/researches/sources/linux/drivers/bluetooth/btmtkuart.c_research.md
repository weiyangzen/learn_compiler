# Research: sources/linux/drivers/bluetooth/btmtkuart.c

## Purpose
Implements MediaTek Bluetooth over serial (`serdev`) for both built-in SoC and standalone UART-attached parts. It adds MediaTek STP framing around H4, performs WMT-based firmware bring-up, manages clocks/regulators/GPIOs for standalone devices, and registers the HCI interface.

## Important APIs/data structures
- `struct btmtkuart_data` distinguishes standalone hardware from built-in SoC variants and supplies a firmware name.
- `struct btmtkuart_dev` holds the HCI device, serdev handle, optional clocks/regulator/GPIOs/pinctrl states, TX queue/work, RX/WMT SKBs, STP parsing state, and embedded `hci_uart`.
- `mtk_hci_wmt_sync()` is the UART transport’s WMT request/response helper.
- STP parsing and receive path use `mtk_stp_split()`, `btmtkuart_recv()`, and `btmtkuart_receive_buf()`.
- Lifecycle hooks are `btmtkuart_open()`, `btmtkuart_close()`, `btmtkuart_flush()`, `btmtkuart_setup()`, `btmtkuart_shutdown()`, and `btmtkuart_probe()/remove()`.
- Standalone device support is concentrated in `btmtkuart_parse_dt()` and the setup logic around clocks, regulator, boot/reset GPIOs, and pinctrl states.

## Control flow
- Probe allocates `btmtkuart_dev`, parses OF match data, installs serdev callbacks, parses DT resources, initializes work and queues, allocates an HCI device, and, for standalone hardware, powers it up through oscillator/boot/reset sequencing before registering the HCI device.
- `open()` opens the serial port, picks an initial baud rate (115200 during standalone bootstrap if a change is needed), resets STP parser state, and enables the runtime power domain/clock required by the SoC path.
- TX wraps each outgoing HCI frame with a 1-byte H4 type, a MediaTek STP header, and a 2-byte STP trailer in `btmtkuart_send_frame()`, then queues the SKB to `btmtkuart_tx_work()`, which drains the queue with `serdev_device_write_buf()`.
- RX accepts arbitrary serial fragments, reconstructs STP framing with `mtk_stp_split()`, and feeds the recovered H4 stream into `h4_recv_buf()`. The event receive hook clones vendor events while a WMT caller is blocked and wakes that caller when `HCI_EV_WMT` arrives.
- `setup()` optionally wakes MCUSYS on standalone parts, may change baud rate through a WMT HIF transaction plus dummy byte/test command, checks whether firmware is already downloaded, downloads the firmware if required, enables the Bluetooth function, and applies low-power parameters.
- `shutdown()` simply sends WMT function control to disable Bluetooth. Remove unregisters the HCI device and releases standalone regulator/clock resources.

## Dependencies
- Linux serdev, regulator, GPIO, pinctrl, clock, PM-runtime, and OF APIs.
- Bluetooth H4 receive code and HCI synchronous command helpers.
- MediaTek shared helpers from `btmtk.h`, especially firmware download and BDADDR programming.

## Integration points
- Registers as a `serdev_device_driver` matched on OF compatible strings for `mediatek,mt7622-bluetooth`, `mediatek,mt7663u-bluetooth`, and `mediatek,mt7668u-bluetooth`.
- Integrates with the shared MediaTek firmware/WMT layer through `mtk_hci_wmt_sync()`.
- Exposes the normal HCI callback set for `open`, `close`, `flush`, `setup`, `shutdown`, `send`, and `set_bdaddr`.

## Risks
- The driver relies on custom STP framing layered over H4; parser desynchronization is handled heuristically by resetting the STP cursor, so persistent framing corruption can stall traffic.
- `btmtkuart_setup()` ignores the return value of `btmtkuart_change_baudrate()` for standalone devices, which can mask a failed baud-rate transition until later commands time out.
- Standalone bring-up assumes specific board wiring or pinctrl states for boot/reset sequencing; DT mismatches will usually fail only at runtime.
- Power-domain handling differs sharply between standalone and built-in configurations, increasing the chance of lifecycle bugs when adding new variants.

## Test/build signals
- Build signals include the OF match table and `module_serdev_device_driver()` registration.
- Runtime success signals include successful serial open, WMT test/function-control completion, firmware patch status reaching done, and low-power configuration command `0xfc7a` succeeding.
- Runtime failure signals are explicit logs for STP framing errors, WMT timeouts, baud-rate transition failures, missing DT resources, or HCI device registration failures.
