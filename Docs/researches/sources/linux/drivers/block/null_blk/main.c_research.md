# Research: sources/linux/drivers/block/null_blk/main.c

## Purpose
`null_blk/main.c` is the main implementation of the null block test driver. It creates synthetic block devices for exercising blk-mq, polling, throttling, memory-backed storage, discard, badblocks, configfs management, optional fault injection, and optional zoned-device behavior.

## Important APIs/data structures
- Global/module parameters (`g_submit_queues`, `g_poll_queues`, `g_memory_backed`, `g_discard`, `g_mbps`, `g_zoned`, and many others) define the default behavior of created devices.
- `enum nullb_device_flags` tracks whether a device is configured, live, throttled, or using write-back cache.
- `struct nullb_page` is the memory/cache backing unit used by the memory-backed mode.
- Configfs plumbing centers on `struct nullb_device`, configfs attributes, `nullb_group_type`, and the `nullb_subsys` subsystem.
- blk-mq integration is driven by `null_mq_ops`, especially `null_queue_rq()`, `null_queue_rqs()`, `null_poll()`, `null_timeout_rq()`, `null_map_queues()`, and `null_init_hctx()`.
- Request execution helpers include `null_handle_cmd()`, `null_process_cmd()`, `null_handle_data_transfer()`, `null_handle_throttled()`, `null_handle_badblocks()`, and `null_handle_flush()`.
- Device lifecycle helpers include `null_alloc_dev()`, `null_validate_conf()`, `null_setup_tagset()`, `null_add_dev()`, `null_del_dev()`, `null_create_dev()`, and `null_destroy_dev()`.

## Control flow
- Module initialization in `null_init()` sanitizes global parameters, initializes fault injection, registers the configfs subsystem, registers a dynamic block major, and creates `nr_devices` initial null devices.
- `null_alloc_dev()` builds a default `struct nullb_device` from module parameters. Configfs attribute stores can then mutate a device definition before power-up.
- Device creation ultimately flows through `null_add_dev()`: validate configuration, allocate a `struct nullb`, allocate queue structures, initialize or share a tag set, configure queue limits, optionally initialize zoned support, allocate a blk-mq disk, assign a device name, set capacity and `fops`, optionally register zoned metadata, and call `add_disk()`.
- blk-mq requests enter `null_queue_rq()`. The function sets up timers for timer IRQ mode, injects synthetic timeouts or requeues when configured, applies throttling, starts the request, and either queues poll completions or directly executes `null_handle_cmd()`.
- `null_handle_cmd()` routes work to badblock checks, zoned processing, data transfer, discard, flush, or memory-backed helpers depending on the request type and device mode.
- Poll-mode requests are appended to a per-queue list and completed in `null_poll()`, which batch-completes requests after running `null_process_cmd()`.
- Removal flows through `null_del_dev()` and `null_destroy_dev()`, which remove the disk, cancel throttling timers, free tag sets, free memory/cache backing, and destroy configfs-owned device state.
- Module exit unregisters configfs and the block major, destroys all remaining devices, and frees the shared global tag set if it was allocated.

## Dependencies
- Heavy dependence on the Linux block layer and blk-mq for queues, disks, polling, timeouts, and shared tag sets.
- Configfs is mandatory for runtime device definition and management.
- Optional fault injection depends on the fault-injection framework.
- Memory-backed mode uses radix trees, pages, and badblocks helpers.
- Optional zoned behavior is delegated through `null_blk.h` to zoned support code and optional tracepoints.

## Integration points
- Integrates with configfs as a subsystem for creating and reconfiguring synthetic devices.
- Integrates with blk-mq via `null_mq_ops` and with the block layer through `null_ops`.
- Uses `null_blk.h` for shared structures and for optional zoned entry points.
- Exposes module parameters for default configuration and runtime experimentation.
- Cooperates with optional tracing and zoned support selected at build time.

## Risks
- This is test-driver code but still concurrency-heavy: polling, timers, throttling, queue remapping, and configfs-driven reconfiguration all interact.
- Shared-tag and shared-tag-bitmap modes mean multiple devices can depend on the same tag-set behavior; regressions can affect cross-device isolation.
- Memory-backed and cache-backed modes maintain their own page/radix-tree lifecycle, which is error-prone around flush and reclamation paths.
- The file deliberately supports many modes in one implementation. Feature interactions such as zoned plus throttled plus memory-backed plus fault injection can be hard to reason about.
- The driver mutates queue topology at runtime and validates some combinations only lazily, so behavioral mismatches can appear only under specific parameter sets.

## Test/build signals
- Build signals are module registration and successful compilation with or without optional fault/zoned/tracing support.
- Runtime signals include `pr_info("disk %s created")`, configfs presence, and successful creation of `nullb%d` disks.
- Negative-path signals include warnings for invalid block size or home node, errors for unsupported legacy queue modes, zone-size validation errors, and informative messages when discard is ignored.
- The driver itself is a test/build signal for the block layer: exercising queue mapping, polling, badblocks, timeouts, throttling, and zoned semantics is the intended validation mechanism.
