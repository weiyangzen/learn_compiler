# Research: sources/linux/include/linux/thunderbolt.h

## Purpose
Declares the Thunderbolt/USB4 service API, including domain state, XDomain properties, service drivers, NHI rings, and DMA frame handling.

## Important APIs/Data Structures
When `CONFIG_USB4` is reachable, the header defines `struct tb`, `tb_property_dir`, `tb_property`, `tb_xdomain`, `tb_protocol_handler`, `tb_service`, `tb_service_driver`, `tb_nhi`, `tb_ring`, and `ring_frame`. APIs cover property parsing/formatting, XDomain path and hop allocation, service driver registration, protocol handler registration, ring allocation/start/stop/free/enqueue/poll, and USB4-to-USB3 port matching.

## Control Flow
The Thunderbolt domain owns locks, workqueues, root switch state, and connection-manager ops. XDomain discovery builds property directories, creates services, and dispatches protocol messages. Ring users allocate TX/RX rings, DMA-map frames, enqueue them, receive callbacks, and stop/free rings on teardown.

## Dependencies
The reachable API depends on device core, IDR/IDA, lists, mutexes, module device tables, PCI, UUIDs, and workqueues. With USB4 unavailable, only `usb4_usb3_port_match()` remains as a false-returning stub.

## Integration Points
Thunderbolt connection managers, USB4 service drivers, DMA rings, PCI NHI hardware, sysfs/debugfs service devices, and cross-domain protocols integrate through this header.

## Risks
Domain and XDomain fields require documented locks. Property keys are limited to eight characters. Ring queueing must respect TX/RX direction, DMA mapping device, cancellation callbacks, and stop races.

## Test/Build Signals
Build reachable and non-reachable USB4 configurations. Runtime tests should cover property serialization, service matching, XDomain request/response, lane bonding, hop allocation, ring TX/RX callbacks, polling mode, and hot-unplug paths.
