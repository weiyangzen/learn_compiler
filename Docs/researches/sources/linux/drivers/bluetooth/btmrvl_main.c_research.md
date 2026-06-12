# Research: sources/linux/drivers/bluetooth/btmrvl_main.c

## Purpose
`btmrvl_main.c` is the transport-independent core of the Marvell Bluetooth driver. It handles vendor command submission, firmware event parsing, power-save/host-sleep state transitions, HCI device registration, the main service kthread, and glue to SDIO-specific transport callbacks.

## Important APIs/data structures
- Public driver entry points:
  - `btmrvl_interrupt()`
  - `btmrvl_check_evtpkt()`
  - `btmrvl_process_event()`
  - `btmrvl_send_module_cfg_cmd()`
  - `btmrvl_pscan_window_reporting()`
  - `btmrvl_send_hscfg_cmd()`
  - `btmrvl_enable_ps()`
  - `btmrvl_prepare_command()`
  - `btmrvl_enable_hs()`
  - `btmrvl_register_hdev()`
  - `btmrvl_add_card()`
  - `btmrvl_remove_card()`
- Key internal helpers:
  - `btmrvl_send_sync_cmd()`
  - `btmrvl_tx_pkt()`
  - `btmrvl_setup()`
  - `btmrvl_service_main_thread()`
  - device-tree helpers `btmrvl_check_device_tree()` and `btmrvl_download_cal_data()`
- Important structures from [`btmrvl_drv.h`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_drv.h:1):
  - `btmrvl_private`, `btmrvl_adapter`, `btmrvl_device`, `btmrvl_event`

## Control flow
- Device bring-up:
  - `btmrvl_add_card()` allocates the private/adapter objects, initializes queues and waitqueues, starts the `btmrvl_main_service` kthread, and marks TX download ready.
  - `btmrvl_register_hdev()` allocates and registers `hci_dev`, installs HCI callbacks, and initializes debugfs when enabled.
  - Bluetooth core later calls `btmrvl_setup()`, which sends `MODULE_BRINGUP_REQ`, configures GPIO/gap defaults, optionally loads DT calibration data, enables SCO routing, enables page-scan reporting, power-save mode, and host-sleep configuration.
- Command path:
  - `btmrvl_send_sync_cmd()` wraps a vendor command into an skb with `MRVL_VENDOR_PKT`, queues it on `adapter->tx_queue`, marks `sendcmdflag`, wakes the service thread, and waits for command completion or surprise removal.
  - `btmrvl_check_evtpkt()` detects `HCI_EV_CMD_COMPLETE`, clears `sendcmdflag`, wakes command waiters, and suppresses vendor-complete events from reaching the stack when appropriate.
- Event path:
  - `btmrvl_process_event()` validates Marvell vendor events (`event->ec == 0xff`) and updates `psmode`, `ps_state`, `hs_state`, or module-config status based on `event->data[0]`.
  - Host-sleep activation wakes `event_hs_wait_q`, which unblocks `btmrvl_enable_hs()`.
- Deferred command/state path:
  - `btmrvl_prepare_command()` drains pending `hscfgcmd`, `pscmd`, and `hscmd` flags by issuing the corresponding vendor operations.
  - `btmrvl_enable_hs()` waits for the firmware host-sleep-enable event with timeout handling.
- Service thread:
  - `btmrvl_service_main_thread()` sleeps until interrupt activity, wakeup retries, or queued TX work appears.
  - On wake it:
    - services hardware interrupt status via `hw_process_int_status`,
    - wakes firmware if TX is queued while in `PS_SLEEP`,
    - otherwise dequeues one skb and sends it through `hw_host_to_card`.
- Teardown:
  - `btmrvl_remove_card()` wakes waiters, stops the thread, removes debugfs, unregisters/frees the HCI device, frees the adapter, and frees the private object.

## Dependencies
- Shared Marvell declarations in [`btmrvl_drv.h`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_drv.h:1).
- SDIO-specific transport types and constants from `btmrvl_sdio.h`.
- Bluetooth core HCI APIs for device lifecycle, synchronous command exchange, and packet accounting.
- Device tree / OF for Marvell wakeup-pin, wakeup-gap, and calibration-data properties.
- Kernel kthread, waitqueue, sk_buff, and PM infrastructure.

## Integration points
- Cooperates with transport backends through callback pointers in `btmrvl_private`:
  - `hw_host_to_card`
  - `hw_wakeup_firmware`
  - `hw_process_int_status`
- Uses debugfs helpers from [`btmrvl_debugfs.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btmrvl_debugfs.c:1) when `CONFIG_DEBUG_FS` is enabled.
- Exposes an HCI device to the Bluetooth core with custom `open`, `close`, `flush`, `send`, `setup`, `set_bdaddr`, and `wakeup` callbacks.

## Risks
- The service model is mostly single-threaded around one kthread, but interrupts, debugfs writes, teardown, and HCI callbacks can all race against it.
- `btmrvl_send_sync_cmd()` relies on `sendcmdflag` plus a single completion wait queue; overlapping vendor commands would be risky if a transport/backend ever violated the expected serialization.
- Several helpers ignore transport-command return codes and still return success, notably `btmrvl_enable_ps()` and `btmrvl_download_cal_data()`, which can hide runtime failures.
- Surprise-removal handling is threaded through many waits, but removal during queued TX or host-sleep transitions still creates edge cases.
- Device-tree calibration download is optional but directly sends vendor config to firmware; malformed DT data can affect runtime radio behavior.

## Test/build signals
- Build signal: depends on Marvell driver headers and SDIO support types remaining consistent.
- Runtime success signals:
  - module bring-up event reports success,
  - DT calibration download logs appear when properties are present,
  - power-save and host-sleep state transitions are reflected in debug logs and adapter state,
  - the service thread drains `tx_queue` and updates HCI stats.
- Failure signals:
  - command-response timeouts from `btmrvl_send_sync_cmd()` and `btmrvl_enable_hs()`,
  - invalid vendor event logs from `btmrvl_process_event()`,
  - TX length validation failures in `btmrvl_tx_pkt()`,
  - registration/allocation failures during card bring-up.
