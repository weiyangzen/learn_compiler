# Research: sources/linux/drivers/hsi/clients/cmt_speech.c

## Purpose
This driver implements the CMT speech HSI client used by Nokia modems. It exposes a misc character device named `cmt_speech` that lets userspace exchange CMT speech protocol commands and data-ready notifications, configure mmap-backed speech buffers, and control the SSI wake line.

## Important APIs/Data Structures
`struct cs_char` is the singleton character-device state: open flag, HSI client, active `cs_hsi_iface`, notification queues, mmap page state, lock, async queue, wait queue, and resolved command/data channel IDs. `struct cs_hsi_iface` owns HSI runtime state: client and SSI master, interface/control/data state bits, mmap config block, buffer geometry, RX/TX slot offsets, command message pool, dedicated data RX/TX messages, wait queue, PM QoS request, and spinlock. `struct char_queue` stores queued 32-bit notifications. File operations include read/write/poll/ioctl/mmap/open/release/fasync.

## Control Flow
Probe initializes the singleton state, resolves HSI channels named `speech-control` and `speech-data`, and registers the misc device. Open enforces single-open semantics, allocates one zeroed mmap page, starts the HSI interface, claims the port, obtains the SSI master, verifies it is running, and starts a persistent control-channel read. Control reads use a zero-length peek followed by a real read, then notify userspace and rearm. Control writes claim a preallocated command message, send it asynchronously, and ensure control reads are active. Data reads use a peek to detect available RX data, then read into the current mmap RX slot, advance `rx_ptr`, notify userspace, and rearm. Data writes are triggered by local `CS_TX_DATA_READY` commands and transmit the selected mmap TX slot. Release stops HSI, frees queues, frees the mmap page, and clears the open flag.

## Dependencies
The driver depends on HSI APIs, SSI protocol helper APIs (`ssip_slave_get_master`, `ssip_slave_running`, `ssip_slave_start_tx`, `ssip_slave_stop_tx`, `ssip_slave_put_master`), CMT speech protocol UAPI from `linux/hsi/cs-protocol.h`, misc devices, mmap VM operations, fasync, wait queues, spinlocks, and CPU latency QoS.

## Integration Points
Userspace integrates through `/dev/cmt_speech`, 32-bit command reads/writes, `poll()`/SIGIO notification, `mmap()` of the shared config/data page, and ioctls `CS_GET_STATE`, `CS_SET_WAKELINE`, `CS_GET_IF_VERSION`, and `CS_CONFIG_BUFS`. The driver integrates with HSI through separately named command and data channels, and with SSI protocol through wake-line and master-client handling. PM QoS is enabled only while the data channel is configured to meet the protocol's 20 ms data-transfer latency target.

## Risks
The driver is singleton-based (`cs_char_data`), so multiple matching HSI clients would share global state incorrectly. It trusts userspace only for ioctl arguments, then duplicates critical mmap buffer parameters into kernel fields; that reduces but does not remove mmap protocol risk. Buffer reconfiguration must wait for in-flight data transfers, and timeout or signal paths can return errors while state is partially transitioned back to opened. Queue growth is bounded for data indications by dropping oldest entries beyond RX buffer count, but control notifications are limited only by allocation success.

## Test/Build Signals
Build requires `CONFIG_CMT_SPEECH` and its Kconfig dependency chain through `SSI_PROTOCOL`. Runtime signals include successful misc device registration, channel-name lookup for `speech-control` and `speech-data`, module log `CMT speech driver added`, single-open behavior, valid mmap of one page, `CS_CONFIG_BUFS` establishing RX/TX offsets in the mapped config block, and async control/data callbacks producing readable notifications.
