# Research: sources/linux/drivers/bluetooth/hci_qca.c
## Purpose
This file implements Qualcomm's HCI UART transport for QCA Bluetooth controllers. It layers the HCI IBS in-band sleep protocol, power sequencing, firmware/rampatch setup, speed transitions, crash-triggered memory dump capture, suspend/resume coordination, and serdev-specific power resources on top of the generic H4 framing model.

## Important APIs/Data Structures
`struct qca_data` is the main runtime state object stored in `hu->priv`. It tracks TX/RX H4 state, IBS state machines (`tx_ibs_state`, `rx_ibs_state`), wake timers, work items, memdump queues and flags, firmware/controller version info, and extensive debug counters.

`struct qca_serdev` holds serdev-side hardware resources such as `bt_en`, optional `sw_ctrl`, `susclk`, configured speeds, firmware-name properties, and `struct qca_power`. `struct qca_device_data` and the `qca_soc_data_*` tables encode SoC-specific regulator sets and capabilities. `struct qca_memdump_info` tracks controller dump collection progress.

Key transport entry points are `qca_open()`, `qca_close()`, `qca_setup()`, `qca_recv()`, `qca_enqueue()`, and `qca_dequeue()`. Important helpers include `qca_set_speed()`, `qca_power_on()`, `qca_power_off()`, `qca_regulator_init()`, `qca_controller_memdump()`, `qca_hw_error()`, and the IBS handlers `device_want_to_wakeup()`, `device_want_to_sleep()`, and `device_woke_up()`.

## Control Flow
`qca_serdev_probe()` builds `qca_serdev` from DT/ACPI match data, firmware-name properties, GPIOs, clocks, regulators, and optional power sequencers, then registers the HCI UART device with `qca_proto`. Capability bits from the SoC match table are converted into HCI quirks and optional HFP offload support.

`qca_open()` allocates and initializes `struct qca_data`, the ordered workqueue, skb queues, timers, locks, and speed defaults. `qca_setup()` then performs the heavy bring-up: validate configured speeds, disable IBS during initialization, power on the controller, optionally read SoC version, transition baud rates, download firmware/NVM with `qca_uart_setup()`, re-enable IBS, install debugfs, and connect HCI reset/hw_error/devcoredump hooks.

The TX path starts in `qca_enqueue()`. If IBS is disabled or suspend is underway, frames are queued directly. Otherwise the function either transmits immediately in `HCI_IBS_TX_AWAKE`, queues in `tx_wait_q` and schedules `qca_wq_awake_device()` in `HCI_IBS_TX_ASLEEP`, or keeps buffering during `HCI_IBS_TX_WAKING`. Timers drive retransmitted wake indications and later host sleep indications.

The RX path runs through `qca_recv()` and `h4_recv_buf()` with a packet table that includes HCI ACL/SCO/EVENT/ISO packets plus the one-byte IBS control opcodes. Vendor event handling in `qca_recv_event()` additionally diverts controller memdump traffic into `qca_controller_memdump_event()` and suppresses certain post-baud-change events on WCN3990.

Error recovery is unusually elaborate. `qca_hw_error()` and `qca_reset()` can trigger a deliberate controller crash buffer, wait for dump collection, abort or complete devcoredump state, and coordinate subsystem restart flags before normal traffic resumes or the device is reset.

## Dependencies
The file depends on the shared HCI UART API, serdev, BT core, debugfs, devcoredump, GPIO, regulator, clock, ACPI/OF matching, power sequencer support, and QCA-specific helpers from `btqca.h`. It also depends on generic H4 reassembly and on HCI core facilities such as quirks, synchronous commands, reset hooks, and non-HCI data-path support.

## Integration Points
This driver binds to multiple Qualcomm-compatible DT and ACPI IDs, including `qcom,qca6390-bt`, `qcom,wcn3990-bt`, `qcom,wcn6750-bt`, `QCOM6390`, and related variants. It consumes properties such as `firmware-name`, `max-speed`, and `qcom,local-bd-address-broken`, plus optional `enable` and `swctrl` GPIOs and power sequencers.

It registers both a serdev driver and an HCI UART protocol implementation. Its integration with the rest of the Bluetooth stack is broad: it sets HCI quirks, exposes debugfs IBS telemetry, registers devcoredump callbacks, and overrides reset/shutdown/wakeup/data-path hooks when the controller capabilities require that.

## Risks
The file contains several intertwined state machines: host/device wake-sleep, firmware download, suspend/resume, subsystem restart, and memdump collection. Because these are coordinated with timers, workqueues, GPIO sequencing, and queue ownership, latent races or missed flag transitions can strand traffic in `tx_wait_q`, leave clocks voted on, or cause suspend timeouts.

Behavior also varies sharply by SoC generation. Some paths require exact speed configuration, some use power pulses at 2400/115200 baud, some suppress vendor events, and some depend on external power-sequencer ownership. Unsupported or partially described hardware can therefore fail in non-obvious ways even when the generic transport appears intact.

The memdump path intentionally crashes hardware, appends dummy data for missing packets, and blocks reset/error handling while collection is in progress. That makes it useful for diagnosis but also means bugs here directly affect recovery latency and stability.

## Test/Build Signals
Build signals include `qca_init()`/`qca_deinit()`, the serdev OF/ACPI tables, and optional `CONFIG_DEV_COREDUMP` behavior. Runtime signals include setup logs naming the SoC family, baud-rate changes, power-sequencer/regulator errors, debugfs `ibs/` counters, and memdump status logs. Successful operation should show `qca_setup()` finishing, IBS state transitions progressing without repeated retransmit errors, and suspend/resume avoiding `SSR or FW download time out` or `Failed to change controller baudrate` messages.
