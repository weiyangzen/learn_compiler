# Research: sources/linux/include/linux/mhi.h

## Purpose
This header is the public host-side interface for the MHI bus. It describes controller configuration, device and driver binding, channel/event-ring layout, execution environments, power states, transfer flags, and controller callbacks.

## Important APIs/Data Structures
Key enums include `mhi_callback`, `mhi_flags`, `mhi_device_type`, `mhi_ch_type`, `mhi_ee_type`, `mhi_state`, `mhi_ch_ee_mask`, `mhi_er_data_type`, and `mhi_db_brst_mode`. Main structures include `mhi_buf`, `image_info`, `mhi_link_info`, `mhi_channel_config`, `mhi_event_config`, `mhi_controller_config`, `mhi_controller`, `mhi_device`, `mhi_result`, and `mhi_driver`.

## Control Flow
Controller drivers populate `mhi_controller` and `mhi_controller_config`, register the controller, map registers and DMA windows, and provide callbacks for status, wake, runtime PM, DMA mapping, register reads/writes, reset, and optional EDL entry. Client drivers bind through `mhi_driver` and receive probe/remove, transfer-completion, and status callbacks.

## Dependencies
The file depends on Linux device model, DMA direction, mutexes, sk_buffs, slab, spinlocks, wait queues, and workqueues. It uses flexible-array/counting annotations for image buffers and references opaque internal MHI objects.

## Integration Points
It is the bridge between physical bus controllers, the MHI core, firmware download/RDDM handling, and channel clients. Event rings, channel masks, doorbell modes, and execution-environment masks are shared contracts with the MHI core and device firmware.

## Risks
Most members are low-level state shared across PM, IRQ, DMA, and workqueue paths. Incorrect channel direction, EE masks, doorbell policy, IOVA range, callback lifetime, or locking can produce data loss, device wake failures, or unrecoverable controller errors.

## Test/Build Signals
Builds must validate all users against the large public struct layout. Runtime signals include successful controller registration, firmware boot, M0/M2/M3 transitions, transfer callbacks, RDDM/error callbacks, and clean suspend/resume behavior.
