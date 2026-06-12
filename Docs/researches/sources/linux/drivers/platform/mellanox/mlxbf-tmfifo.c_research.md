# Research: sources/linux/drivers/platform/mellanox/mlxbf-tmfifo.c

## Purpose
`mlxbf-tmfifo.c` implements the BlueField TmFifo transport driver. It creates virtio console and virtio-net devices over a shared hardware FIFO, moves packet headers and payload words between virtqueues and the FIFO, handles FIFO interrupts and timer-driven recovery, and provides generation-specific register setup for BlueField systems.

## Important APIs and Data Structures
- The platform driver is named `bf-tmfifo` and binds ACPI ID `MLNXBF01`.
- `struct mlxbf_tmfifo` is the device context containing mapped resources, RX/TX register pointers, FIFO sizes, pending event bits, IRQ metadata, work item, timer, active RX/TX vring pointers, locks, and registered virtual devices.
- `struct mlxbf_tmfifo_vdev` wraps a `struct virtio_device`, feature/status fields, RX/TX vrings, console or net config, and the console circular TX buffer.
- `struct mlxbf_tmfifo_vring` tracks DMA-allocated vring memory, current descriptor chain state, packet length, padding recovery, available index, virtio ID, and TX timeout.
- `struct mlxbf_tmfifo_msg_hdr` is the 8-byte FIFO packet header containing service type and network-order payload length.
- `mlxbf_tmfifo_virtio_config_ops` supplies virtio feature, status, config, find-vqs, delete-vqs, and reset operations.

## Control Flow
- Probe reads the ACPI UID to distinguish BF3 layout, allocates the FIFO context, maps two platform resources, assigns RX/TX data/status/control pointers, requests four IRQs, programs FIFO watermarks, creates console and network virtio devices, starts the house-keeping timer, and marks the device ready.
- IRQ handlers only set pending event bits and schedule deferred work. The timer periodically sets RX-HWM and TX-LWM events to recover missed interrupts and keep traffic moving.
- Virtqueue notifications set RX or TX pending bits. Console TX is first copied into a circular buffer so blocking console paths with interrupts disabled can be serviced quickly.
- `mlxbf_tmfifo_work_handler()` serializes FIFO access with a mutex and processes TX before RX. `mlxbf_tmfifo_rxtx()` checks FIFO availability, handles padding recovery, sends buffered console data, and advances one descriptor at a time.
- RX starts by reading a FIFO header, selecting the console or net vring based on header type, validating network MTU, optionally entering drop mode, then copying payload words into descriptors. TX builds a header from descriptor length, writes it, and streams descriptor data as 64-bit words.
- Completed packets are released into the virtio used ring, memory barriers make ring updates visible, and `vring_interrupt()` notifies the virtio upper layer.
- Remove and failure paths call `mlxbf_tmfifo_cleanup()` to stop the timer, disable IRQs, cancel work, unregister virtio devices, and free vrings.

## Dependencies
- Uses ACPI, platform MMIO resources, IRQs, timers, workqueues, mutexes/spinlocks, DMA coherent allocation, EFI variables, virtio core, virtio console, virtio net, virtio ring helpers, Ethernet helpers, and bitfield macros from `mlxbf-tmfifo-regs.h`.
- Reads EFI variable `RshimMacAddr` to seed the virtio-net MAC address, falling back to a built-in default.
- Requires TMFIFO hardware that presents the expected RX/TX registers and interrupts.

## Integration Points
- Registers virtio console and virtio-net devices consumed by standard Linux virtio drivers.
- Shares one hardware FIFO between console and network services, using the message header type field for demultiplexing.
- ACPI provides resources, IRQs, and UID-based hardware layout selection.
- The peer side of the FIFO is expected to understand the same 8-byte header, network-order payload length, and keepalive zero-length packets.

## Risks
- FIFO access is highly stateful; descriptor, active-vring, and packet-length bookkeeping must stay consistent or traffic can stall.
- Network TX timeout recovery drops outstanding packets and emits zero padding, relying on the peer to discard or treat the result as a corrupted frame.
- RX drop mode is used when no buffer exists or an oversized packet arrives; mistakes here could leak stale data or fail to drain the FIFO.
- The driver uses `phys_to_virt()` on virtio descriptor addresses from coherent memory; changing allocation or DMA assumptions would require review.
- Console and network share FIFO capacity, with a reserved TX fraction for console; changing reserve logic can starve one service.

## Test and Build Signals
- Build requires virtio, virtio ring, virtio console/net headers, ACPI, EFI, and Mellanox platform support.
- Probe success should register a virtio console and virtio-net device, request four IRQs, and set FIFO watermarks.
- Runtime validation should cover console output under interrupt-disabled paths, bidirectional network traffic, MTU rejection/drop behavior, BF3 and non-BF3 register layouts, timer recovery after missed interrupts, and removal while descriptors are pending.
