# Research: sources/linux/drivers/soc/qcom/qmi_interface.c

## Purpose
`qmi_interface.c` provides the kernel QMI transport layer over QRTR sockets. It manages QRTR name-service lookups and server advertisements, asynchronous receive work, transaction IDs, response matching, handler dispatch, and encoded request/response/indication transmission.

## Important APIs/Data Structures
Public APIs include `qmi_handle_init()`, `qmi_handle_release()`, `qmi_add_lookup()`, `qmi_add_server()`, `qmi_txn_init()`, `qmi_txn_wait()`, `qmi_txn_cancel()`, `qmi_send_request()`, `qmi_send_response()`, and `qmi_send_indication()`. The driver operates on `struct qmi_handle`, `struct qmi_txn`, `struct qmi_service`, `struct qmi_ops`, and `struct qmi_msg_handler` defined in QMI headers.

The handle maintains a QRTR datagram socket, local sockaddr, receive buffer, ordered workqueue, IDR of active transactions, lists of lookups, discovered lookup results, advertised services, and callback tables.

## Control Flow
Initialization sets up locks, IDR, lists, receive work, handlers/callbacks, receive buffer sizing, workqueue, and QRTR socket creation. The socket callbacks queue `qmi_data_ready_work()`, which drains packets with `kernel_recvmsg()`. Control packets from `QRTR_PORT_CTRL` update lookup results or notify callbacks. Data packets are dispatched either to a custom `ops->msg_handler` or to the default QMI handler.

For incoming responses, `qmi_handle_message()` finds the transaction by header transaction ID. If the transaction has a destination descriptor, it decodes directly and completes the transaction; otherwise it invokes a registered message handler. For incoming requests/indications, it creates a temporary transaction using the incoming transaction ID and calls the matching handler.

Sending allocates an encoded message with `qmi_encode_message()`, serializes access through `sock_lock`, and sends through `kernel_sendmsg()`. Network reset recreates the socket, removes old lookup results, calls the optional reset callback, and re-advertises lookups and services.

## Dependencies
The file depends on QRTR sockets, kernel networking, workqueues, completions, mutexes, IDR, sock tracepoints, and the QMI encoder/decoder in `qmi_encdec.c`. It is the runtime substrate for QMI descriptor users such as the PD mapper.

## Integration Points
Clients register lookups to discover remote services and receive `new_server`/`del_server` callbacks. Servers register service IDs so other QRTR participants can discover them. Message handlers connect numeric QMI message IDs and types to decode descriptors and callbacks. The QRTR control-plane interaction is encoded with `struct qrtr_ctrl_pkt`.

## Risks
Transaction lifetime is concurrency-sensitive: responses lock both `txn_lock` and per-transaction locks while wait/cancel removes IDR entries. A response arriving after timeout is ignored once the IDR entry is removed. `qmi_handle_release()` assumes a valid socket and must prevent socket callbacks from dereferencing released state by clearing `sk_user_data` and cancelling work. Network reset must correctly republish registrations or services disappear. Handler decode sizes and descriptors must match incoming data to avoid decode failures.

## Test/Build Signals
The module exports the core QMI interface symbols and has no platform probe. Build coverage requires QRTR and QMI headers plus networking support. Runtime signals include QRTR NEW_SERVER/DEL_SERVER callbacks, successful transaction waits, request handlers receiving decoded structures, and service registration packets sent to the QRTR control port. There are no direct self-tests in this file.
