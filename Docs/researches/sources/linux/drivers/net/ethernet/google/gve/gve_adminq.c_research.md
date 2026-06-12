# Research: sources/linux/drivers/net/ethernet/google/gve/gve_adminq.c

## Purpose
`gve_adminq.c` implements the gVNIC admin queue control path. It allocates/releases the admin queue, submits synchronous commands, parses device status codes, discovers device capabilities, configures device resources, creates/destroys Tx/Rx queues, registers page lists, reports stats/link speed/NIC timestamps, retrieves PTYPE maps, configures flow steering, and configures or queries RSS.

## Important APIs/Data Structures
- Admin queue lifecycle: `gve_adminq_alloc()`, `gve_adminq_release()`, and `gve_adminq_free()`.
- Command submission internals: `gve_adminq_issue_cmd()`, `gve_adminq_kick_and_wait()`, `gve_adminq_execute_cmd()`, and `gve_adminq_execute_extended_cmd()`.
- Device discovery: `gve_adminq_describe_device()`, `gve_process_device_options()`, `gve_parse_device_option()`, `gve_enable_supported_features()`, and default descriptor/RSS helpers.
- Device resources: `gve_adminq_configure_device_resources()` and `gve_adminq_deconfigure_device_resources()`.
- Queue control: `gve_adminq_create_tx_queues()`, `gve_adminq_create_rx_queues()`, single Rx create/destroy helpers, and destroy variants.
- QPL and reporting: `gve_adminq_register_page_list()`, `gve_adminq_unregister_page_list()`, `gve_adminq_report_stats()`, `gve_adminq_report_link_speed()`, `gve_adminq_report_nic_ts()`, and `gve_adminq_get_ptype_map_dqo()`.
- Flow/RSS: `gve_adminq_add_flow_rule()`, delete/reset/query helpers, `gve_adminq_configure_rss()`, and `gve_adminq_query_rss_config()`.

## Control Flow
Admin queue allocation creates a coherent DMA pool buffer, programs BAR0 admin queue registers differently for older and newer PCI revisions, initializes counters and lock state, and marks the admin queue ready. Command execution requires an empty queue for single-command APIs, copies a command into the ring, increments per-op counters, rings the admin doorbell, waits for the event counter to catch up, and parses each completed status into Linux errno values. Batched queue create/destroy paths hold `adminq_lock`, enqueue multiple commands, and kick once.

Describe-device allocates a descriptor buffer, sends `DESCRIBE_DEVICE`, walks variable-length device options with bounds checks, selects queue format in priority order, sets descriptor counts/RSS defaults, enables DQO feature bits, records MAC/MTU/counter/QPL information, and applies supported optional features such as jumbo frames, flexible buffer sizes, ring-size modification, flow steering, RSS config, and NIC timestamp support. Queue commands populate different fields for GQI vs DQO and RDA vs QPL. Extended flow-rule commands allocate coherent memory for the larger inner command and wrap it in `GVE_ADMINQ_EXTENDED_COMMAND`. RSS and flow queries allocate admin buffers, execute commands, validate returned lengths, and copy results into driver caches or ethtool output.

## Dependencies
- Kernel DMA pool/coherent allocation, PCI, MMIO big-endian accessors, mutexes, and sleep APIs.
- `gve.h` for `struct gve_priv`, queue structures, feature state, reset hook, and queue-format helpers.
- `gve_adminq.h` for command opcodes and packed command structures.
- `gve_register.h` for BAR0 register layout and status masks.

## Integration Points
- Probe and reset paths allocate/administer the admin queue, describe the device, configure resources, and verify compatibility.
- Ring setup/teardown code calls queue create/destroy and page-list registration functions.
- EtHTool flow steering and RSS operations use the flow and RSS admin commands.
- PTP code uses NIC timestamp reporting when supported.
- Stats work uses `gve_adminq_report_stats()` and link-speed reporting uses `gve_adminq_report_link_speed()`.

## Risks
- Admin queue timeout returns `-ENOTRECOVERABLE`; callers must reset or avoid further use after timeout.
- All command structures use big-endian fields; missed conversions can corrupt device commands.
- Variable-length device option parsing must preserve descriptor bounds; it currently rejects options extending past `total_length`.
- Queue format selection priority affects all later data-path behavior.
- Flow-rule configure timeout triggers `gve_reset(priv, true)` from the admin command path, so callers must tolerate reset side effects.
- Query result length validation is essential before copying device-written data into caches.
- Admin queue release loops can warn about unrecoverable platform errors while intentionally waiting to avoid memory corruption.

## Test/Build Signals
- Build should catch command structure field mismatches against `gve_adminq.h`.
- Probe tests should confirm admin queue register programming, describe-device parsing, queue-format selection, MAC/MTU setup, and feature flags.
- Queue bring-up/down should exercise batched create/destroy commands for GQI/DQO and RDA/QPL modes.
- RSS and flow steering ethtool tests should validate configure/query paths and cache invalidation.
- Fault-injection around admin statuses and timeouts should validate errno mapping and reset behavior.
