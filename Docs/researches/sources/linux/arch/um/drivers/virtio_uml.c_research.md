# Research: sources/linux/arch/um/drivers/virtio_uml.c

## Purpose
- Implements UML's vhost-user virtio frontend, handling socket protocol negotiation, virtqueue lifecycle, config access, interrupt delivery, and reconnect handling.

## Important APIs/Data Structures
- Key types include declared structs `virtio_uml_platform_data`, `virtio_uml_device`, `virtio_uml_vq_info`.
- Primary callable surface includes `full_sendmsg_fds`, `full_read`, `vhost_user_recv_header`, `vhost_user_recv`, `vhost_user_check_reset`, `vhost_user_recv_resp`, `vhost_user_recv_u64`, `vhost_user_recv_req`, `irq_set_irq_wake`, `platform_driver_register`.
- Important constants/macros include `MAX_SUPPORTED_QUEUE_SIZE`, `to_virtio_uml_device`, `vu_err`.
- Lifecycle or registration hooks appear via `module_init(virtio_uml_init)`.

## Control Flow
- Startup negotiates ownership and features with the vhost-user peer, then configures memory tables, virtqueues, and request/reply sockets before the `virtio_device` is registered.
- Runtime requests are serialized into `struct vhost_user_msg` packets, sent over the main socket or request socket, and decoded by helpers such as `vhost_user_recv_resp()` and `vhost_user_recv_req()`.
- Connection loss is detected through receive errors, converted into `conn_broken_wk` work, and followed by teardown or recovery steps that update queue state, interrupt wiring, and registered-device status.

## Dependencies
- It directly includes `linux/module.h`, `linux/of.h`, `linux/platform_device.h`, `linux/slab.h`, `linux/string_choices.h`, `linux/virtio.h`, `linux/virtio_config.h`, `linux/virtio_ring.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- This file is UML's vhost-user frontend and therefore bridges the Linux virtio core, the protocol definitions in `vhost_user.h`, the shared UML time-travel hooks, and the host socket wrapper layer.
- It also exposes `virtio_uml_set_no_vq_suspend()` through the small public header in `include/linux/virtio-uml.h`, giving other UML code a knob over queue suspend behavior.
- The module init path is the architectural registration point that makes these devices available to the rest of the UML runtime.

## Risks
- Protocol negotiation is stateful and multi-step; feature mismatches, short reads, or wrong reply flags can leave the device half-initialized with stale queue state.
- The code intentionally interleaves socket I/O with time-travel scheduling support, so blocking assumptions are more delicate than a normal virtio frontend.
- Connection reset handling must coordinate teardown with registration state and wakeups, or the guest can observe dangling interrupts, broken queues, or duplicate recovery work.

## Test/Build Signals
- Registration/build signals include `module_init(virtio_uml_init)`, which shows how the file enters UML boot or module setup.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
