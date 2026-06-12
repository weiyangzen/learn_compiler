# Research: sources/linux/arch/powerpc/kernel/fadump.c

## Purpose
This file implements firmware-assisted dump support for powerpc. It handles memory reservation for crash preservation, firmware registration/unregistration, crash-time capture triggering, ELF core header construction, reserved-memory release after a dump, and the sysfs/debugfs control surface exposed to userspace.

## Important APIs/Data Structures
- The global `static struct fw_dump fw_dump;` is the central state container. It tracks platform operations, reservation bounds, dump-active state, boot-memory copy metadata, note buffers, parameter area support, and registration status.
- Platform callbacks under `fw_dump.ops` drive almost every firmware-specific action: DT scan, metadata setup, bootmem minimum queries, registration, invalidation, unregistration, processing, region display, trigger, and cleanup.
- Memory range helpers use `struct fadump_memory_range` and `struct fadump_mrange_info`, including the static `reserved_mrange_info` for firmware-reserved ranges parsed from device tree.
- Public or externally used entry points include `fadump_reserve_mem`, `setup_fadump`, `crash_fadump`, `fadump_setup_param_area`, `fadump_append_bootargs`, `fadump_setup_cpu_notes_buf`, `fadump_update_elfcore_header`, `fadump_free_cpu_notes_buf`, `is_fadump_memory_area`, `is_fadump_active`, and `should_fadump_crash`.
- Sysfs-facing handlers include `enabled_show`, `registered_show/store`, `mem_reserved_show`, `hotplug_ready_show`, `bootargs_append_show/store`, and `release_mem_store`.

## Control Flow
- Early boot starts with device-tree discovery through `early_init_dt_scan_fw_dump`, which delegates to RTAS or OPAL scan helpers and also parses `reserved-ranges`.
- `fadump_reserve_mem` is the main reservation step. When dump capture is not already active, it computes boot-memory size, splits it into firmware-copyable regions, locates a suitably aligned reservation that avoids reserved ranges, optionally sets up metadata, and reserves the final chunk with memblock.
- If the kernel is booting as a capture kernel with an active prior dump, `fadump_reserve_mem` instead preserves the crash area and marks hugepages unusable.
- `setup_fadump` runs at `subsys_initcall_sync()`. It creates sysfs/debugfs files, prints configuration, and then either:
  - processes an active dump via `fadump_process`, which builds `elfcorehdr`, asks platform code to populate CPU notes, and publishes `elfcorehdr_addr`, or
  - initializes the memory structure and registers the reserved dump with firmware via `register_fadump`.
- At crash time, `crash_fadump` elects exactly one crashing CPU with `cmpxchg`, collects registers and vmcoreinfo into the firmware header, optionally waits for secondaries after system reset, and then calls `fw_dump.ops->fadump_trigger`.
- Userspace can inspect or change state through sysfs. `registered_store` handles runtime re-registration and unregistration; `release_mem_store` invalidates an active dump and releases preserved memory for general use.
- Cleanup flows through `fadump_cleanup`, `fadump_invalidate_release_mem`, `fadump_release_memory`, and buffer-free helpers to make reserved memory reusable and to reset exported vmcore state safely.

## Dependencies
- Core kernel dependencies include memblock, crash dump infrastructure, ELF note/core helpers, CMA, hugetlb, debugfs, sysfs, OF/flat-DT parsing, and CPU/hotplug primitives.
- Architecture dependencies include `asm/fadump.h`, `asm/fadump-internal.h`, `asm/prom.h`, `asm/interrupt.h`, and platform-specific OPAL/RTAS helpers referenced through `fw_dump.ops`.
- This file assumes a valid crash-info header layout, `pt_regs`, `cpumask`, and vmcoreinfo note contract shared with the capture kernel.

## Integration Points
- Integrates with firmware through the callback table in `fw_dump.ops`; this is the key abstraction boundary between generic fadump policy and RTAS/OPAL implementation details.
- Hooks into early boot through DT scanning, memblock reservation, and initcalls.
- Hooks into panic/crash flow through `crash_fadump` and `crash_kexec_post_notifiers = true`.
- Exposes user controls under `/sys/kernel/fadump` plus compatibility symlinks and a `debugfs` `fadump_region` file.
- Publishes `elfcorehdr_addr` for `/proc/vmcore` consumers after a preserved crash is processed.

## Risks
- Reservation sizing and placement are sensitive to memory holes, reserved-ranges, firmware copy limits, and `memory_limit`; errors here can make fadump impossible or corrupt preserved memory.
- The boot-memory relocation math (`fadump_relocate`, `boot_mem_dest_addr`, PT_LOAD generation) must match firmware behavior exactly or vmcore exports will be inconsistent.
- Runtime sysfs operations modify global dump state and depend on mutex discipline; invalidation, re-registration, and vmcore teardown are race-prone areas.
- Compatibility checks are limited to header magic, endianness, and a few structure sizes; subtler producer/consumer mismatches across kernels could still break processing.

## Test/Build Signals
- Build signals include successful compilation under powerpc configurations with and without `CONFIG_PRESERVE_FA_DUMP`, and optional `CONFIG_CMA`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_PROC_VMCORE`.
- Runtime signals include correct logging during reservation, successful sysfs/debugfs creation, successful firmware registration, valid `/proc/vmcore` export after a preserved crash, and successful memory release through `release_mem`.
- Negative-path signals are also important: header compatibility failures, insufficient reservation space, too many boot-memory holes, or metadata setup failures all intentionally disable or invalidate fadump.

