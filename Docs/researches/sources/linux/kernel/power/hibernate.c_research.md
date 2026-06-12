# Research: sources/linux/kernel/power/hibernate.c

## Purpose
`hibernate.c` orchestrates kernel hibernation and resume from hibernation. It coordinates policy selection, process freezing, device quiesce/resume phases, architecture snapshot and restore hooks, swap image read/write, platform hibernation operations, sysfs controls, and boot parameters.

## Important APIs/Data Structures
- `hibernate()` is the main entrypoint for saving a hibernation image and powering down or test-restoring.
- `software_resume()` and `software_resume_initcall()` locate, validate, and restore a saved image during boot or explicit resume-device updates.
- `hibernation_snapshot()`, `hibernation_restore()`, and `hibernation_platform_enter()` are shared with the in-kernel path and `/dev/snapshot`.
- `hibernate_quiet_exec()` runs a caller-supplied function while devices and tasks are frozen.
- `hibernation_set_ops()` installs `struct platform_hibernation_ops`; `hibernation_mode` selects platform, shutdown, reboot, suspend, or test-resume behavior.
- `hibernate_atomic`, `in_suspend`, `freezer_test_done`, `swsusp_resume_device`, `swsusp_resume_block`, `hib_comp_algo`, and `hibernate_compressor` hold cross-stage state.
- Sysfs attributes include `disk`, `resume`, `resume_offset`, `image_size`, and `reserved_size`; boot options include `resume=`, `resume_offset=`, `hibernate=`, `noresume`, `resumewait`, `resumedelay=`, and `nohibernate`.

## Control Flow
`hibernate()` first checks lockdown, secretmem, CXL memory, and compressor availability. It locks `system_transition_mutex`, acquires the hibernation singleton, notifies PM clients, syncs and optionally freezes filesystems, freezes userspace, creates basic memory bitmaps, then calls `hibernation_snapshot()`.

`hibernation_snapshot()` begins platform hibernation if requested, preallocates image memory, freezes kernel threads, prepares devices, reclaims shmem, suspends the console, restricts GFP I/O and filesystem allocation flags, freezes devices, and calls `create_image()`. `create_image()` finishes device noirq suspend, disables secondary CPUs, suspends syscore state, saves CPU state, and invokes `swsusp_arch_suspend()`, after which control returns either in the original kernel with `in_suspend` set or in the restored kernel with `in_suspend` cleared.

If image creation succeeds in the original kernel, `hibernate()` builds `SF_*` flags, calls `swsusp_write()`, frees snapshot memory, and powers down via `power_down()` unless `test_resume` is selected. Resume paths call `swsusp_check()`, select the compressor from header flags, freeze tasks, then `load_image_and_restore()`, which reads the image via `swsusp_read()` and enters `hibernation_restore()`.

`hibernation_restore()` quiesces devices and delegates to `resume_target_kernel()`. That path suspends devices, calls platform pre-restore hooks, disables CPUs and IRQs, suspends syscore, restores highmem, and calls `swsusp_arch_resume()`, which normally transfers execution into the restored image.

## Dependencies
- Internal PM helpers from `power.h`, especially snapshot, swap, suspend, freezer, PM notifier, and GFP-mask helpers.
- Device power management: `dpm_prepare()`, `dpm_suspend*()`, `dpm_resume*()`, and `dpm_complete()`.
- Architecture hooks: `swsusp_arch_suspend()`, `swsusp_arch_resume()`, CPU state save/restore, optional `arch_resume_nosmt()`, and `hibernate_resume_nonboot_cpu_disable()`.
- Platform hooks from `struct platform_hibernation_ops`.
- Crypto acomp availability for LZO/LZ4 hibernation compression.
- Block/swap helpers in `swap.c`, memory snapshot helpers in `snapshot.c`, and suspend-to-RAM helpers in `suspend.c`.

## Integration Points
- `/sys/power/state` reaches `hibernate()` through `main.c` when `disk` is written.
- `/sys/power/disk`, `/sys/power/resume`, `/sys/power/resume_offset`, `/sys/power/image_size`, and `/sys/power/reserved_size` expose hibernation policy and sizing.
- `late_initcall_sync(software_resume_initcall)` performs automatic resume after devices are available.
- Platform and firmware code integrate through `hibernation_set_ops()` and `system_entering_hibernation()`.
- `/dev/snapshot` reuses `hibernation_snapshot()`, `hibernation_restore()`, and `hibernation_platform_enter()` for userspace-driven hibernation.

## Risks
- Hibernation relies on strict ordering of notifiers, freezer state, device PM phases, CPU hotplug, IRQ disabling, and syscore suspend; missed cleanup can leave tasks frozen, GFP masks restricted, swap signatures modified, or devices in a partially suspended state.
- The low-level suspend/restore calls intentionally resume at non-local control-flow points, so `in_suspend` must be interpreted correctly after `swsusp_arch_suspend()`.
- Resume is unsafe if the stored image belongs to a different kernel, machine state, memory size, or hardware signature; validation failures must abort before memory overwrite.
- Compressor availability is checked before save and restore, but header flag interpretation must remain aligned with `power.h` and `swap.c`.
- Hibernation is disabled under lockdown, active secret memory, or active CXL memory because saving RAM image contents can violate security or platform assumptions.

## Test/Build Signals
- Build coverage depends on `CONFIG_HIBERNATION`, optional `CONFIG_SUSPEND`, `CONFIG_PM_DEBUG`, `CONFIG_STRICT_KERNEL_RWX`, LZO/LZ4 crypto options, and architecture swsusp support.
- Runtime signals include `PM: hibernation entry`, image allocation/write/read speed messages, `resume from hibernation`, and `hibernation exit`.
- Sysfs smoke tests can read/write `/sys/power/disk`, `image_size`, `reserved_size`, `resume`, and `resume_offset`.
- `hibernate=test_resume` and PM test levels exercise image creation and restore checks without requiring final poweroff.
