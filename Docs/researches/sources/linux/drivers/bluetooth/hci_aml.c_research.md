# Research: sources/linux/drivers/bluetooth/hci_aml.c

## Purpose
`hci_aml.c` implements an Amlogic Bluetooth HCI UART protocol and its `serdev` binding. It powers the controller, parses firmware metadata, downloads ICCM/DCCM images through vendor TCI commands, configures RF and baud rate, resets the chip into normal execution, and then carries standard H4 HCI traffic.

## Important APIs/data structures
- `struct aml_serdev`: long-lived device context containing the embedded `hci_uart`, GPIO/regulator/clock handles, device-match data, and firmware name.
- `struct aml_data`: protocol runtime state containing the RX reassembly skb and TX queue.
- `struct aml_device_data`: match-data parameters such as ICCM/DCCM offsets and coexistence mode.
- `struct aml_fw_len`: firmware header describing ICCM and DCCM lengths in the combined firmware file.
- `aml_send_tci_cmd()`: generic helper for vendor/private TCI commands used throughout setup.
- Setup helpers:
  - `aml_update_chip_baudrate()`
  - `aml_download_firmware()`
  - `aml_send_firmware()` / `aml_send_firmware_segment()`
  - `aml_config_rf()`
  - `aml_start_chip()`
  - `aml_dump_fw_version()`
  - `aml_check_bdaddr()`
- Transport hooks:
  - `aml_open()`, `aml_close()`, `aml_flush()`, `aml_setup()`
  - `aml_enqueue()`, `aml_dequeue()`, `aml_recv()`
- Device binding:
  - `aml_serdev_probe()`, `aml_serdev_remove()`, `aml_serdev_shutdown()`

## Control flow
1. `aml_init()` registers both the `serdev` driver and the `HCI_UART_AML` protocol.
2. On probe, `aml_serdev_probe()` allocates `aml_serdev`, binds it to the `serdev_device`, registers the HCI UART device, and stores SoC-specific match data.
3. `aml_open()` parses device properties/resources (`enable` GPIO, `firmware-name`, `vddio`, clock), checks hardware flow control, and allocates protocol queues.
4. `aml_setup()` performs controller bring-up in sequence:
   - powers the controller on;
   - updates the controller UART baud rate and then the host side baud rate;
   - downloads firmware by enabling firmware events, powering RAM, reading firmware header lengths, sending ICCM and DCCM sections in `AML_FIRMWARE_OPERATION_SIZE` chunks, and disabling firmware events;
   - programs RF single/double antenna mode;
   - starts the chip by enabling hard memory transactions and issuing hardware reset bits;
   - waits for startup, queries/logs firmware version, sends a standard HCI reset, and checks whether the BDADDR is still the known default.
5. After setup, normal traffic uses H4 framing via `aml_recv()` and queued TX via `aml_enqueue()`/`aml_dequeue()`.
6. Removal or shutdown unregisters the UART device and powers the controller off.

## Dependencies
- HCI UART core and generic H4 receive logic.
- Linux `serdev`, GPIO, regulator, clock, firmware, and device-property APIs.
- Bluetooth sync command helpers for vendor TCI commands and standard HCI reset/address reads.
- Device-tree match data for compatible strings such as `amlogic,w155s2-bt` and `amlogic,w265s2-bt`.

## Integration points
- Registers a `serdev_device_driver` named `hci_uart_aml` and a UART protocol named `AML`.
- Binds to DT compatibles in `aml_bluetooth_of_match` and consumes `firmware-name`, `enable` GPIO, `vddio`, and clock resources from firmware/DT.
- Exposes `aml_set_bdaddr()` to the HCI core during setup so higher layers can program the public address if needed.

## Risks
- Firmware file format is implicit: the code expects a combined blob with `struct aml_fw_len` followed by ICCM and DCCM data at specific offsets. Any packaging mismatch breaks download.
- `aml_send_firmware_segment()` casts arbitrary segment bytes to `u32 *` when calling the TCI helper; this assumes the vendor command treats the payload as raw bytes and does not care about alignment semantics.
- Power sequencing has multiple external dependencies (regulator, LPO clock, enable GPIO). Partial failures can leave the controller powered or clocked incorrectly.
- The default-BDADDR check only marks a quirk; it does not fix the address automatically.

## Test/build signals
- Build signals: `aml_init()`/`aml_deinit()` register both driver and protocol; `MODULE_DEVICE_TABLE(of, aml_bluetooth_of_match)` documents supported DT bindings.
- Runtime success signals: successful power-on, baud switch, firmware download, firmware version log, HCI reset, and absence of TCI error responses.
- Runtime failure signals: missing DT resources, flow-control rejection, firmware load/download failure, non-zero vendor response status, or H4 frame reassembly errors in `aml_recv()`.
