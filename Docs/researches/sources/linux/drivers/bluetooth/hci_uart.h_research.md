# Research: sources/linux/drivers/bluetooth/hci_uart.h
## Purpose
This header defines the shared contract for Linux Bluetooth HCI UART transports. It names protocol IDs, ioctl numbers, common state bits, the transport callback structure, the per-instance `hci_uart` object, and the generic H4 packet-descriptor helpers used by multiple UART drivers.

## Important APIs/Data Structures
`struct hci_uart_proto` is the main interface between transport drivers and the common UART core. It specifies identity fields (`id`, `name`, `manufacturer`, default speeds) plus the required transport callbacks: `open`, `close`, `flush`, `setup`, `set_baudrate`, `recv`, `enqueue`, and `dequeue`.

`struct hci_uart` is the runtime object shared between generic code and protocol drivers. It stores the serdev or tty endpoint, the bound `hci_dev`, protocol flags, work items, private data, TX bookkeeping, and negotiated speed/alignment metadata.

`struct h4_recv_pkt` plus the `H4_RECV_*` macros describe packet framing for H4-style receive parsers. The exported function list includes registration (`hci_uart_register_proto()`, `hci_uart_register_device_priv()`), teardown (`hci_uart_unregister_device()`), transmit helpers, baud-rate helpers, and optional protocol init/deinit hooks gated by Kconfig symbols.

## Control Flow
This header does not execute code itself, but it defines the sequence that the rest of the UART subsystem follows: protocol modules register an `hci_uart_proto`, transport instances populate `struct hci_uart`, generic code registers the HCI device, and incoming H4 byte streams are reassembled according to the packet tables declared with `struct h4_recv_pkt`.

The flag definitions also shape state transitions in the implementation files. `HCI_UART_PROTO_READY`, `HCI_UART_REGISTERED`, and the TX state bits coordinate registration and write-worker behavior, while `HCI_UART_RAW_DEVICE`, `HCI_UART_EXT_CONFIG`, and `HCI_UART_VND_DETECT` influence quirk handling and setup policy.

## Dependencies
The header depends on Bluetooth core types such as `struct hci_dev`, `struct sk_buff`, and HCI packet constants, plus kernel primitives such as workqueues and per-cpu rwsems. The optional protocol init/deinit declarations depend on the corresponding `CONFIG_BT_HCIUART_*` symbols.

## Integration Points
All HCI UART transport implementations in `drivers/bluetooth/` include this header. It is the common ABI between protocol drivers like QCA/Nokia and the generic glue in `hci_serdev.c` or line-discipline backends. The H4 packet macros also integrate directly with `h4_recv_buf()` users that add transport-specific packet types around the standard ACL/SCO/EVENT/ISO definitions.

## Risks
Because this header centralizes protocol IDs and state-bit numbering, changes here can break ioctl compatibility, protocol registration ordering, or shared flag semantics across multiple drivers. The `HCI_UART_MAX_PROTO` and enumerated protocol IDs must stay synchronized with the set of supported transports.

It also exposes both serdev and tty fields in the same runtime object, so implementations must be careful to use only the valid transport endpoint for their mode.

## Test/Build Signals
Build signals are mostly compile/link integration: protocol drivers must match this callback signature, and Kconfig-gated declarations must line up with compiled modules. Runtime signals appear indirectly through successful protocol registration, correct packet parsing via `h4_recv_buf()`, and expected quirks/flags taking effect in the generic UART core.
