# Research: sources/linux/drivers/vdpa/vdpa_sim/vdpa_sim.c

## Purpose
This file is the generic vDPA simulator core. It implements reusable `vdpa_config_ops`, virtqueue state, worker execution, IOTLB mapping, optional VA access, reset/suspend/resume, and allocation/free support for simulator front ends.

## Important APIs/Data Structures
Public APIs are `vdpasim_create` and `vdpasim_schedule_work`. Important structures include `vdpasim`, `vdpasim_virtqueue`, `vdpasim_dev_attr`, and local `vdpasim_mm_work`. The file defines two config-ops tables: `vdpasim_config_ops` for incremental DMA map/unmap and `vdpasim_batch_config_ops` for whole-map replacement.

## Control Flow
`vdpasim_create` validates attributes/features, allocates the vDPA device with optional VA mode, starts a kthread worker, allocates config/VQ/IOTLB state, initializes pass-through IOTLB ranges, and returns the simulator. Queue readiness initializes vringh over either VA or IOTLB-backed rings. Kicks schedule the worker if running, or mark a pending kick before resume. Reset clears queues, mappings if requested, features, status, running state, and generation. Config callbacks copy data through front-end `get_config`/`set_config` hooks.

## Dependencies
The core depends on vDPA, vringh, kthread workers, vhost IOTLB, DMA mapping APIs, virtio byte order helpers, and front-end callbacks supplied through `vdpasim_dev_attr`.

## Integration Points
`vdpa_sim_net.c` and `vdpa_sim_blk.c` create concrete devices by filling `vdpasim_dev_attr`. The vDPA core calls this file's ops for queue/config/status/mapping behavior. Front-end work functions run on the simulator worker and process virtqueue descriptors.

## Risks
The global module parameters `batch_mapping`, `max_iotlb_entries`, and `use_va` change mapping behavior. VA mode depends on binding a valid mm to the worker. Queue state stores split-ring avail index only. IOTLB updates use spinlocks while VQ state uses a mutex, so ordering must remain consistent.

## Test/Build Signals
Build requires vringh and vhost IOTLB symbols. Runtime signals include successful simulator management-device add, vDPA device registration by front ends, descriptor processing after kicks, and correct behavior across suspend/resume/reset with pending kicks.
