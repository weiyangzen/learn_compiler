# Research: sources/linux/include/linux/mhi_ep.h

## Purpose
This header defines the endpoint-side MHI bus API. It lets endpoint controller drivers expose an MHI function to a host and lets endpoint client drivers bind to channels and queue data toward the host.

## Important APIs/Data Structures
`MHI_EP_DEFAULT_MTU` supplies a default receive unit. `struct mhi_ep_channel_config` and `struct mhi_ep_cntrl_config` describe endpoint channels and controller limits. `struct mhi_ep_db_info`, `struct mhi_ep_buf_info`, `struct mhi_ep_cntrl`, `struct mhi_ep_device`, and `struct mhi_ep_driver` hold doorbell state, transfer buffers, controller state, bus devices, and client callbacks. Public APIs include endpoint driver registration, controller registration, power up/down, queue-empty checks, and `mhi_ep_queue_skb()`.

## Control Flow
An endpoint controller registers `mhi_ep_cntrl` with a channel config, powers up the endpoint stack, receives host state/channel doorbells through workqueue-backed workers, and uses controller callbacks to read/write host memory and raise interrupts. Client drivers bind through `mhi_ep_driver` and receive UL/DL transfer callbacks.

## Dependencies
It includes DMA direction and the host-side `linux/mhi.h`, sharing `mhi_state`, `mhi_device_type`, `mhi_device_id`, and `mhi_result`. It also relies on device model, workqueues, mutexes, spinlocks, lists, slab caches, and sk_buffs through declared members.

## Integration Points
The controller callback table is the hardware abstraction: IRQ raising, host-memory mapping, sync and async transfers. The bus macros connect endpoint drivers to module registration and driver-model probing.

## Risks
`struct mhi_ep_cntrl` exposes many internal synchronization and cache fields; bad lifetime or callback behavior can corrupt host context copies or race state transitions. Async buffer callbacks must preserve `mhi_ep_buf_info` ownership until completion.

## Test/Build Signals
Compile coverage comes from endpoint controller and client drivers. Runtime signals include controller registration, host-driven MHI state transitions, channel doorbell processing, async transfer completion, successful SKB queuing, and clean power-down.
