# Research: sources/linux/drivers/bluetooth/hci_intel.c

## Purpose
`hci_intel.c` implements Intel’s UART Bluetooth driver, combining controller power/reset handling, Intel bootloader firmware download, baud-rate switching, low-power-mode (LPM) sideband packets, and ACPI platform integration for host-wake GPIO/IRQ signaling.

## Important APIs/data structures
- `struct intel_device` is the platform-side resource object: reset GPIO, optional IRQ, bound `hci_uart`, and `hu_lock` for PM/remove coordination.
- `struct intel_data` is the per-open protocol state with `rx_skb`, `txq`, `busy_work`, flags, and parent `hu`.
- State bits such as `STATE_BOOTLOADER`, `STATE_DOWNLOADING`, `STATE_BOOTING`, `STATE_LPM_ENABLED`, `STATE_SUSPENDED`, and `STATE_LPM_TRANSACTION` drive nearly all control decisions.
- `intel_setup()` is the main bring-up routine: version detection, firmware name selection, firmware download, reset into operational firmware, DDC loading, and final speed programming.
- `intel_set_baudrate()` sends Intel VSCs and coordinates host/controller speed switching.
- `intel_recv_event()` interprets Intel vendor events to complete firmware-download and boot waits.
- `intel_recv_lpm()` handles LPM sideband packets and wake/suspend acknowledgements.

## Control flow
- Probe path:
  - `intel_probe()` allocates `intel_device`, adds ACPI GPIO mappings, resolves reset and optional host-wake IRQ, marks the platform device wake-capable, and stores the object on `intel_device_list`.
- Open path:
  - `intel_open()` allocates protocol state, initializes `busy_work`, associates it with the UART, powers on the matching platform device, and sets `STATE_BOOTING` when power was managed successfully.
- Setup path:
  - `intel_setup()` waits for boot readiness, reads Intel version, distinguishes bootloader vs operational firmware, validates supported hardware variants, reads boot params, selects `.sfi` and `.ddc` firmware names, downloads firmware through `btintel_download_firmware()`, waits for completion event, possibly restores init speed, sends Intel reset into operational firmware, waits for boot event, enables LPM support if the matched platform device allows wake, loads DDC config, issues standard HCI reset, and finally switches to operational speed.
- TX/RX path:
  - `intel_enqueue()` runtime-resumes the matched platform device before queueing traffic.
  - `intel_dequeue()` injects a synthetic command-complete for Intel reset while in bootloader mode, then prepends the H4 type byte.
  - `intel_recv()` uses `h4_recv_buf()` with both normal HCI packets and Intel LPM packets.
- LPM path:
  - `intel_lpm_suspend()` and `intel_lpm_resume()` exchange sideband packets through the TX queue and wait on flag transitions.
  - `intel_irq()` handles host-wake interrupts by forcing LPM resume and bumping autosuspend.
- Close path:
  - `intel_close()` cancels work, powers the device off, purges queues, and frees state.

## Dependencies
- Bluetooth core and Intel helper library `btintel`.
- Generic HCI UART and H4 reassembly infrastructure.
- Linux firmware loading, workqueues, wait-bit primitives, ACPI GPIO mapping, PM runtime, GPIO, IRQ, and platform-device support.

## Integration points
- Registers as HCI UART protocol `HCI_UART_INTEL`.
- Registers a platform driver `hci_intel` for ACPI IDs `INT33E1` / `INT33E3`.
- Uses `btintel_set_diag`, `btintel_set_bdaddr`, `btintel_read_version`, `btintel_read_boot_params`, `btintel_download_firmware`, `btintel_send_intel_reset`, and `btintel_load_ddc_config`.
- Cooperates with runtime/system PM through wake-capable platform devices tied to the same parent UART.

## Risks
- Bring-up depends on multiple timed waits for bootloader and firmware events; missing vendor events or lost flags cause hard timeouts.
- Host speed changes are staged around firmware/reset state; a mismatch can strand the device at the wrong baud.
- The platform-device matching model is indirect, based on shared UART parents, and can fail if topology assumptions change.
- LPM uses sideband packets and IRQ wakeups in parallel with the normal HCI queue, creating race potential during suspend/resume and remove.
- The driver only supports specific Intel hardware variants and firmware variants; unsupported revisions fail early by design.

## Test/build signals
- Build signals:
  - ACPI-only platform binding with PM hooks.
  - Depends on Intel helper APIs for firmware and diagnostics.
- Runtime signals:
  - “Found device firmware”, “Firmware loaded in ... usecs”, and “Device booted in ... usecs” are primary success markers.
  - Vendor event processing in `intel_recv_event()` is critical; failures show up as download or boot timeouts.
  - LPM health is reflected by suspend/resume ACK handling and `STATE_TX_ACTIVE` notifications.
