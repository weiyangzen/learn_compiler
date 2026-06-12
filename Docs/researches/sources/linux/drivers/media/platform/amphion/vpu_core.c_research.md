# Research: sources/linux/drivers/media/platform/amphion/vpu_core.c

## Purpose

This file implements the child VPU core platform driver and the shared runtime lifecycle for firmware cores. It parses reserved memory, initializes RPC/interface state, manages firmware loading and boot, allocates DMA buffers, assigns instances to cores, handles runtime/system power transitions, and registers per-core debugfs and message workqueues.

## Important APIs/Data Structures

- `struct vpu_core` from `vpu.h` is initialized and managed here, including firmware/RPC/log/activity buffers, instance bitmap/list, workqueues, mailbox channels, and state.
- `struct vpu_core_resources imx8q_enc` and `imx8q_dec` describe firmware names, dimension limits, stride, RPC/log sizes, and per-instance activity memory.
- Public helpers include `csr_writel()`, `csr_readl()`, `vpu_alloc_dma()`, `vpu_free_dma()`, `vpu_core_set_state()`, `vpu_request_core()`, `vpu_release_core()`, `vpu_inst_register()`, `vpu_inst_unregister()`, `vpu_core_find_instance()`, and `vpu_get_resource()`.
- The platform driver `amphion_vpu_core_driver` binds `nxp,imx8q-vpu-encoder` and `nxp,imx8q-vpu-decoder` child nodes.

## Control Flow

- `vpu_core_probe()` allocates a core, reads match data and alias id, maps reserved boot/RPC memory with `vpu_core_parse_dt()`, maps MMIO, checks codec availability, initializes mailboxes and interface private data, configures system/log buffers, enables runtime PM, registers the core with the parent VPU, and creates debugfs files.
- Firmware boot starts in `vpu_request_core()` when a DEINIT core is selected. It resumes runtime PM, loads firmware if needed, calls platform boot hooks, waits for boot completion, reads firmware version and max instance count, and marks the core active.
- Instance registration uses `vpu_inst_register()` to request a suitable core, validate active state, allocate an instance id from `instance_mask`, link into `core->instances`, assign per-instance activity memory, and create debugfs state.
- Instance unregister clears pending commands, removes debugfs, releases the instance id, updates hang/deinit state, and can reset a hung core after all instances are gone.
- Runtime PM resume requests mailboxes; runtime suspend frees mailboxes. System suspend snapshots active firmware, cancels work, and drops VPU refs; resume reboots or resets firmware and resumes work.
- Core removal shuts firmware down, unregisters from parent, unmaps memory, disables PM, and destroys locks/work resources.

## Dependencies

- Uses platform, OF reserved memory, runtime PM, firmware loading, DMA coherent allocation, workqueue, kfifo, completion, and device-link infrastructure.
- Calls platform/interface hooks from `vpu_rpc.h` and SoC-specific operations selected in `vpu_rpc.c`.
- Uses mailbox setup from `vpu_mbox.c`, message work callbacks from `vpu_msgs.c`, debugfs functions from `vpu_dbg.c`, and command reset/snapshot helpers from `vpu_cmds.c`.
- Depends on the parent `vpu_dev` created by `vpu_drv.c`.

## Integration Points

- Parent driver calls `vpu_core_driver_init()`/`vpu_core_driver_exit()` from module init/exit.
- V4L2 instance open/start paths bind to a core through `vpu_request_core()` and `vpu_inst_register()`.
- Firmware messages use `vpu_core_find_instance()` to safely take a reference to the target instance by firmware index.
- Debugfs and power-management paths expose or alter core state, including firmware reset on debugfs write.
- Reserved memory layout is shared with firmware and must satisfy interface memory-region checks.

## Risks

- Reserved memory parsing assumes two regions and enough RPC space for RPC, log, and activity areas. Bad device tree data can produce invalid firmware memory maps.
- Core state depends on both runtime PM and firmware power-state hooks; mismatches can cause false active/hang/deinit transitions.
- Instance id allocation uses bitmaps and list membership under `core->lock`; missing locks can race ISR message dispatch and teardown.
- Firmware boot/restore waits on completions from mailbox ISR handling; mailbox or interrupt failures surface as boot/reset timeouts.
- `pm_runtime_resume_and_get()` return handling is critical because mailbox channels and firmware state are tied to runtime PM.

## Test/Build Signals

- Build signal: `vpu_core_driver_init()` and `vpu_core_driver_exit()` link from the parent driver.
- Probe signal: logs show core id/type, firmware load, firmware version, and active state after boot.
- Device-tree signal: boot and RPC reserved memory regions map successfully and RPC region passes uncached memory check.
- Runtime signal: opening encoder/decoder instances increments request counts and instance masks; closing releases them and debugfs entries disappear.
- PM signal: suspend/resume should snapshot active cores, restore firmware, and keep message workqueues functioning.
