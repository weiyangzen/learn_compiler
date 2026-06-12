# Research: sources/linux/drivers/soc/ti/knav_qmss_queue.c

## Purpose
Implements the Keystone Navigator Queue Manager Subsystem, including hardware queue open/close, descriptor push/pop, notifier dispatch, descriptor pool allocation, queue manager MMIO setup, PDSP firmware loading, link RAM programming, and descriptor-region configuration.

## Important APIs/Data Structures
Exported APIs include `knav_qmss_device_ready`, `knav_queue_open`, `knav_queue_close`, `knav_queue_device_control`, `knav_queue_push`, `knav_queue_pop`, `knav_pool_create`, `knav_pool_destroy`, descriptor map/unmap/translate helpers, and `knav_pool_count`. Main structures come from `knav_qmss.h`: `knav_device`, `knav_queue_inst`, `knav_queue`, `knav_range_info`, `knav_qmgr_info`, `knav_pdsp_info`, `knav_region`, and `knav_pool`.

## Control Flow
Probe enables runtime PM, reads the global queue range, maps queue managers, optionally loads and starts PDSP firmware, parses queue pools/ranges, configures link RAM, allocates descriptor regions, creates queue instances, and sets `device_ready`. Queue open selects by type or ID under `knav_dev_lock`, enforces shared/exclusive rules, allocates a handle with percpu stats, and opens range-specific IRQ/accumulator resources for the first user. Push writes descriptor pointer/size to hardware, pop reads hardware or accumulator software descriptors, and pool APIs carve descriptor regions into queue-backed free lists.

## Dependencies
Depends on OF topology for `qmgrs`, `queue-pools`, `descriptor-regions`, `linkram0`, optional `linkram1`, and optional `pdsps`; firmware `ks2_qmss_pdsp_acc48.bin`; DMA mapping; runtime PM; IRQ mapping/affinity; RCU; debugfs; and accumulator helpers from `knav_qmss_acc.c`.

## Integration Points
Packet DMA and network clients use the exported queue and pool APIs for descriptor lifecycle. Accumulator ranges call back into `knav_queue_notify`, while general pending queues use direct IRQ handlers. Debugfs exposes active queue handles and statistics through `qmss`.

## Risks
The file uses a singleton `kdev`, so multiple QMSS devices are not independent. Region allocation uses a sorted pool list with a dummy tail and can fail on fragmentation. Remove is marked TODO, so full resource release relies mostly on devres and error paths. PDSP firmware absence is tolerated, but accumulator ranges then fail if they require a started PDSP.

## Test/Build Signals
Build with Keystone QMSS, firmware loading, DMA mapping, and debugfs. Runtime checks include qmgr/region/linkram probe logs, `knav_qmss_device_ready()` true, queue open by type and ID, descriptor pool fill/empty counts, accumulator and QPEND notifier callbacks, and `qmss` debugfs stats reflecting pushes, pops, notifications, and error counters.
