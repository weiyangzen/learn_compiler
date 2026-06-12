# Research: sources/linux/drivers/bluetooth/btnxpuart.c

## Purpose
Implements the NXP Bluetooth serial driver, including bootloader-driven firmware download for multiple chip families, power-save/wakeup policy, independent reset handling, firmware dump collection, and normal HCI UART transport over `serdev`.

## Important APIs/data structures
- `struct btnxpuart_dev` is the central runtime object: HCI/serdev handles, TX queue, firmware-download offsets/state, baud rates, wait queues, power-save state, optional reset control, and embedded `hci_uart`.
- `struct ps_data` encapsulates host-to-controller and controller-to-host wake signaling, sleep timers, GPIO/IRQ resources, and serialized sleep-state transitions.
- Firmware-download helpers include `nxp_download_firmware()`, `nxp_request_firmware()`, `nxp_recv_chip_ver_v1()`, `nxp_recv_fw_req_v1()`, `nxp_recv_chip_ver_v3()`, `nxp_recv_fw_req_v3()`, `nxp_fw_change_timeout()`, and `nxp_fw_change_baudrate()`.
- Runtime HCI hooks include `nxp_setup()`, `nxp_post_init()`, `nxp_shutdown()`, `nxp_reset()`, `nxp_enqueue()`, `btnxpuart_open()/close()/flush()`, and `nxp_set_bdaddr()`.
- Crash handling uses `nxp_coredump()`, `nxp_process_fw_dump()`, and `nxp_coredump_notify()`.
- Power-save orchestration uses `ps_setup()`, `ps_init()`, `ps_control()`, `ps_wakeup()`, `send_ps_cmd()`, and `send_wakeup_method_cmd()`.

## Control flow
- Probe allocates the device object, reads baud-rate properties, initializes CRC tables, enables regulator/reset resources, allocates and registers the HCI device, configures power-save GPIO/IRQ resources with `ps_setup()`, and registers devcoredump support.
- `setup()` begins by checking for bootloader signature traffic through `nxp_check_boot_sign()`. If the bootloader is active, `nxp_download_firmware()` waits on request/response exchanges emitted by the chip and serviced through `btnxpuart_receive_buf()` plus the custom H4 receive table. If firmware is already running, the driver skips download and just publishes a `KOBJ_CHANGE` uevent.
- Firmware download is fully controller-driven. V1 and V3 bootloaders send chip/version indications and chunk requests; the driver responds by selecting the right firmware/helper image, acknowledging each request, optionally changing bootloader timeout or UART speed, and streaming either helper or main firmware bytes until a zero-length request signals completion.
- Normal TX goes through `nxp_enqueue()`, which intercepts specific vendor commands from userspace, updates internal power-save or baud-rate state when needed, and otherwise prepends the H4 packet type and queues the frame to `btnxpuart_tx_work()`.
- Power save maintains host sleep state with timers and work items. Traffic restarts the idle timer, expired idle schedules sleep entry, and outbound work first tries to wake the controller if the link is asleep.
- Reset/coredump handling is integrated with HCI error flow: an injected hardware error marks independent-reset mode, firmware dump packets are recognized as ACL data with handle `0x0fff`, and devcoredump lifecycle changes trigger userspace uevents.
- Remove either aborts an in-progress firmware download or restores the firmware baud rate, then cleans up power-save state, unregisters HCI, and reasserts reset.

## Dependencies
- Linux serdev, firmware loader, CRC8/CRC32 helpers, GPIO, IRQ, regulator, reset-control, timers, and system sleep PM APIs.
- Bluetooth H4 receive helpers, HCI command helpers, devcoredump, diagnostic receive paths, and HCI quirk/callback infrastructure.
- Uses device properties such as `fw-init-baudrate`, `max-speed`, `firmware-name`, `device-wakeup`, `nxp,wakein-pin`, `nxp,wakeout-pin`, `wakeup-source`, and `local-bd-address`.

## Integration points
- Registers a `serdev_device_driver` matched on `nxp,88w8987-bt` and `nxp,88w8997-bt`.
- Integrates with bootloader protocols directly through the custom `nxp_recv_pkts[]` H4 receive table, rather than through a separate flashing layer.
- Integrates with userspace via HCI vendor commands, `HCI_QUIRK_USE_BDADDR_PROPERTY`, devcoredump uevents, and firmware-ready uevents.
- Integrates with system sleep through `nxp_serdev_suspend()`/`resume()` and optional wake IRQ wiring.

## Risks
- The bootloader download path is stateful and multiplexes helper firmware, timeout changes, baud-rate changes, and main-image data over the same request stream; state skew can require a full power cycle.
- Many paths depend on timing (`wait_event_interruptible_timeout`, `msleep(1200)`, UART break delays, 60-second firmware timeout), making failures sensitive to board or firmware variance.
- `nxp_enqueue()` rewrites behavior for specific vendor commands originating from userspace; malformed payload lengths are passed through, but partially matching commands can still change driver state.
- Power-save correctness depends on optional GPIO, DTR, BREAK, or wake IRQ mechanisms selected from DT/properties; unsupported combinations degrade at runtime rather than compile time.
- The firmware-dump path assumes ACL handle `0x0fff` is reserved for dump fragments and allocates up to `NXP_FW_DUMP_SIZE`.

## Test/build signals
- Build signals include the OF match table, system-sleep PM ops, optional `CONFIG_DEV_COREDUMP` hook, and `module_serdev_device_driver()` registration.
- Runtime success signals include bootloader requests arriving, firmware download completion waking the wait queue, uevents announcing `FW_READY`, and post-init successfully applying baud rate, wakeup method, and power-save commands.
- Runtime failure signals include explicit logs for missing firmware, CRC/timeouts during bootloader exchange, aborted downloads, frame reassembly failures, failed vendor-command responses, and coredump state transitions.
