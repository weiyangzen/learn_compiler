# Research: sources/linux/net/qrtr/tun.c

## Purpose
Provides a userspace tunnel endpoint for QRTR through the `qrtr-tun` miscdevice. It allows tests or user processes to act as QRTR endpoints by reading outbound wire packets and writing inbound wire packets.

## Important APIs/Data Structures
- `struct qrtr_tun` contains a QRTR endpoint, skb queue, and read waitqueue.
- `qrtr_tun_send()` queues outbound QRTR skbs for userspace reads.
- `qrtr_tun_read_iter()` dequeues one skb and copies packet bytes to userspace.
- `qrtr_tun_write_iter()` copies user bytes into a kernel buffer and posts them to QRTR.
- `qrtr_tun_open()` and `qrtr_tun_release()` register/unregister one QRTR endpoint per open file.

## Control Flow
Opening the miscdevice allocates a tunnel instance, initializes queues, sets `ep.xmit`, stores it in `filp->private_data`, and registers the endpoint. QRTR outbound packets call `qrtr_tun_send()`, which enqueues the skb and wakes readers. Reads block unless data is queued or the file is nonblocking; they copy up to the requested length and free the skb. Writes reject zero length and oversize allocations, copy bytes from the iterator, submit them via `qrtr_endpoint_post()`, and return the original length on success. Release unregisters the endpoint, purges queued skbs, and frees the instance.

## Dependencies
Depends on miscdevice registration, file iter I/O, poll waitqueues, skbuff queues, userspace copy helpers, and the QRTR endpoint API.

## Integration Points
Selected by `CONFIG_QRTR_TUN` and built as `qrtr-tun.o`. Exposes `/dev/qrtr-tun` through a dynamic minor and plugs into QRTR as another endpoint transport.

## Risks
Read truncation discards the remainder of an skb because the skb is freed after a partial copy. Writes allocate a full kernel buffer proportional to user input, bounded only by `KMALLOC_MAX_SIZE`. Release does not explicitly wake blocked readers after unregister, so blocked reads rely on queued data or signals.

## Test/Build Signals
Build requires miscdevice and QRTR core support. Runtime signals include device registration, open/register, poll readability, blocking and nonblocking reads, partial read behavior, valid and invalid packet writes, endpoint unregister on close, and queue purge without skb leaks.
