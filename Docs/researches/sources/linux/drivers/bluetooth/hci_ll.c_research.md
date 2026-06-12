# Research: sources/linux/drivers/bluetooth/hci_ll.c

## Purpose
`hci_ll.c` implements Texas Instruments’ HCILL low-power extension layered on top of H4 UART transport, plus serdev-based firmware download and optional BDADDR provisioning for TI connectivity chips such as CC256x and WL18xx families.

## Important APIs/data structures
- `enum hcill_states_e` defines the link power state machine: `HCILL_ASLEEP`, `HCILL_ASLEEP_TO_AWAKE`, `HCILL_AWAKE`, `HCILL_AWAKE_TO_ASLEEP`.
- `struct ll_device` stores the serdev-facing resources: embedded `hci_uart`, serdev pointer, enable GPIO, optional external clock, cached BDADDR, and a quirk flag.
- `struct ll_struct` is the protocol-private state with `rx_skb`, active TX queue, `tx_wait_q`, spinlock, and HCILL state.
- `send_hcill_cmd()` creates the one-byte HCILL control packets.
- `ll_enqueue()` is the main power-aware TX path: send immediately if awake, or queue-and-wake if asleep.
- `download_firmware()` parses TI `.bts` firmware scripts and executes SEND/WAIT/DELAY actions.
- `ll_setup()` performs GPIO reset, waits for CTS, downloads firmware, applies BDADDR and quirks, and optionally sends a vendor baud-rate command.

## Control flow
- Open path:
  - `ll_open()` allocates protocol state, initializes queues/spinlock, sets state to `HCILL_AWAKE`, and enables the external clock for serdev devices.
- TX power path:
  - `ll_enqueue()` prepends H4 type and routes traffic according to HCILL state.
  - If asleep, it moves traffic to `tx_wait_q`, sends `HCILL_WAKE_UP_IND`, and transitions to `HCILL_ASLEEP_TO_AWAKE`.
  - `__ll_do_awake()` drains waiting traffic into the active TX queue once the link is awake.
- RX path:
  - `ll_recv()` uses `h4_recv_buf()` with both normal HCI packet types and HCILL sideband packet types.
  - `ll_recv_frame()` dispatches HCILL sleep/wake indication/acknowledgement packets to state handlers.
- Firmware/setup path:
  - `read_local_version()` validates that the controller manufacturer is TI.
  - `download_firmware()` derives a `TIInit_<chip>.<maj>.<min>.bts` filename, parses actions, and sends each HCI command synchronously except for baud-rate update commands, which are ignored.
  - `ll_setup()` retries firmware download up to three times around GPIO reset cycles, then applies BDADDR, setup quirks, and optional speed change.
- Close path:
  - `ll_close()` purges queues, frees RX state, powers down via GPIO, disables the external clock, and frees protocol memory.

## Dependencies
- Generic H4 receive infrastructure.
- TI firmware script formats/types from `linux/ti_wilink_st.h`.
- Serdev, GPIO, clk, OF, and nvmem subsystems.
- Bluetooth core HCI command helpers.

## Integration points
- Registers HCI UART protocol `HCI_UART_LL`.
- Registers serdev driver `hci-ti` with OF matches for TI controller families.
- Exposes `ll_set_bdaddr()` as the HCI device’s `set_bdaddr` callback.
- Reads optional `bd-address` nvmem cell and `max-speed` DT property.

## Risks
- HCILL behavior is stateful and concurrent; wrong lock/state handling drops packets or leaves the controller asleep.
- Firmware download depends on correct `.bts` action parsing and compatible version naming derived from the controller.
- The setup path retries reset/download loops, but repeated failure leaves the device unusable with limited fallback.
- BDADDR handling uses `BDADDR_NONE` as an error sentinel, which is subtle and easy to mishandle in later maintenance.
- Clock/GPIO sequencing is platform-sensitive, especially for serdev-attached parts.

## Test/build signals
- Build signals:
  - Serdev-specific setup is compiled under `CONFIG_SERIAL_DEV_BUS`.
  - OF match table covers TI chip families.
- Runtime signals:
  - Successful CTS wait, firmware download, and optional baud-rate command indicate bring-up success.
  - HCILL diagnostics such as unexpected sleep/wake packets or illegal states are the key low-power troubleshooting signals.
