# Research: sources/linux/drivers/bluetooth/btmtksdio.c

## Purpose
Implements the MediaTek Bluetooth-over-SDIO transport. It handles SDIO ownership arbitration, interrupt-driven TX/RX, WMT command synchronization, chip-specific firmware setup, runtime PM, wake handling, optional GPIO reset, and registration of the HCI device.

## Important APIs/data structures
- `struct btmtksdio_data` describes each supported chip family with firmware name, chip ID, low-power mailbox support, and runtime-PM support.
- `struct btmtksdio_dev` is the per-device runtime object holding the HCI device, SDIO function, work item, TX queue/state bits, cached vendor event SKB, and optional reset GPIO.
- `mtk_hci_wmt_sync()` is the transport-specific WMT request/response engine.
- TX/RX are driven by `btmtksdio_tx_packet()`, `btmtksdio_rx_packet()`, `btmtksdio_txrx_work()`, and `btmtksdio_interrupt()`.
- Ownership and PM helpers include `btmtksdio_drv_pmctrl()`, `btmtksdio_fw_pmctrl()`, and the runtime/system suspend/resume callbacks.
- Setup/shutdown/reset hooks are `btmtksdio_setup()`, `btmtksdio_shutdown()`, and `btmtksdio_reset()`.
- Chip-specific helpers include `mt76xx_setup()`, `mt79xx_setup()`, register read/write wrappers, SCO/I2S enablement, and GPIO-reset pinmux configuration.

## Control flow
- Probe allocates `btmtksdio_dev`, initializes work and queues, allocates/registers an HCI device, installs SDIO-specific callbacks, temporarily disables runtime PM, optionally sets device wakeup capability, and tries to obtain an optional reset GPIO from DT.
- `open()` enables the SDIO function, claims driver ownership from firmware, configures interrupt behavior and block size, enables the IRQ handler, and starts the transport in an interrupt-driven mode.
- `setup()` branches by chip ID. MT7663/MT7668 use the older `mt76xx_setup()` path that checks firmware state, downloads firmware if needed, enables the Bluetooth function, and applies low-power settings. MT7902/MT7921 use the `mt79xx_setup()` path built around the shared 79xx downloader, then enable SCO/I2S, wideband speech, and optional GPIO reset wiring.
- RX/TX work runs in `btmtksdio_txrx_work()`: grab runtime-PM usage, claim the SDIO host, disable interrupts, poll `CHISR`, acknowledge status, handle firmware mailbox/ownership notifications, send queued packets when `TX_EMPTY` appears, and drain RX FIFO packets based on `CRPLR`.
- RX packet handling strips the MediaTek SDIO header, derives the Bluetooth payload length from the H4 packet type metadata, trims padding, and forwards events/ACL/SCO frames through either `hci_recv_frame()` or diagnostic/coredump paths.
- WMT commands use the normal HCI opcode `0xfc6f`, then rely on the receive-event path to clone the vendor event and wake the blocked caller when `HCI_EV_WMT` arrives.
- Shutdown disables the Bluetooth function with a WMT function-control command unless a hardware reset is already active. Remove ensures `close()` is run, balances runtime-PM state, and unregisters the HCI device.
- Suspend/resume hand ownership back to firmware or reclaim it, with a special `BT_WAKE_ENABLED` path to convert SDIO IRQ activity into wakeup events during system sleep.

## Dependencies
- Linux SDIO/MMC APIs, runtime PM, GPIO consumer APIs, and DT helpers.
- Bluetooth core/H4 receive helpers, HCI synchronous command helpers, and MediaTek shared helpers from `btmtk.h`.
- Uses shared exported helpers such as `btmtk_setup_firmware()`, `btmtk_setup_firmware_79xx()`, and `btmtk_set_bdaddr()`.

## Integration points
- Registers an `sdio_driver` matched on MediaTek SDIO IDs for MT7663, MT7668, MT7961/7921, and MT7902.
- Integrates with the shared MediaTek helper layer through WMT command callbacks and shared firmware/coredump semantics.
- Exposes HCI callbacks for `open`, `close`, `reset`, `setup`, `shutdown`, `send`, and `wakeup`.
- Integrates with system PM through both runtime and system sleep ops, and with DT through the optional `reset` GPIO and special MT7921 node lookup.

## Risks
- The TX/RX worker uses a polling loop around interrupt status with a jiffies timeout; mistakes there can cause extra CPU usage or missed FIFO work.
- Firmware ownership handoff is chip-sensitive and depends on low-power mailbox bits; if PM control fails, later WMT commands and data transfers will fail in non-obvious ways.
- `btmtksdio_setup()` computes a firmware name and then immediately overwrites it with a hard-coded format for MT79xx devices, which is brittle if naming conventions diverge.
- Reset logic toggles GPIO and runtime-PM state while also conditionally enabling/disabling the SDIO function; partial failures can leave the transport open but not fully owned.
- Runtime autosuspend is enabled only for some chips and can be disabled permanently by firmware-dump traffic, so observed power behavior is highly data-path dependent.

## Test/build signals
- Build signals include the `module_sdio_driver()` registration, `module_param(enable_autosuspend, ...)`, and dependence on `CONFIG_PM`.
- Runtime success signals include successful ownership polls, `BTMTK_WMT_*` status transitions, HCI registration, SCO-setting commands succeeding, and optional runtime PM enabling.
- Runtime failure signals include `bt_dev_err()` reports for mailbox/ownership timeouts, invalid SDIO RX framing, firmware setup failures, reset polling failures, and failed wake/reset GPIO acquisition.
