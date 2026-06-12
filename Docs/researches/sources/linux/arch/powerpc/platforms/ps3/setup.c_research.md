# Research: sources/linux/arch/powerpc/platforms/ps3/setup.c

## Purpose
This file defines core PS3 machine setup. It installs the machine descriptor, captures firmware version information, wires restart/poweroff/halt/panic handlers to LV1 or system-manager services, preallocates platform-specific buffers, exposes firmware state via sysfs, and initializes PS3-specific memory and SMP hooks.

## Important APIs/data structures
Key globals are `ps3_gpu_mutex`, `ps3_firmware_version`, and the preallocation descriptors `ps3fb_videomemory` and `ps3flash_bounce_buffer`. Public helpers are `ps3_get_firmware_version()` and `ps3_compare_firmware_version()`. `ps3_setup_arch()` is the main architecture hook, while `ps3_probe()` and `define_machine(ps3)` bind the platform into `ppc_md`. Early parameter handlers `early_parse_ps3fb()` and `early_parse_ps3flash()` let boot arguments resize or disable platform buffers.

## Control flow
Boot-time parsing may adjust framebuffer or flash allocation sizes before normal init. `ps3_setup_sysfs()` runs as a `core_initcall`, creates `/sys/firmware/ps3/fw-version`, and exports the formatted firmware version string. During machine setup, `ps3_setup_arch()` reads LV1 version info, formats it, initializes SPU platform ops, optionally installs SMP ops, preallocates GPU/flash memory, assigns `ppc_md.power_save`, and initializes OS-area support. `ps3_probe()` performs late probe work, saves OS-area parameters, and installs `pm_power_off`. Panic/restart/poweroff/halt handlers stop other CPUs before invoking PS3-specific system-manager operations.

## Dependencies
The file depends on generic powerpc machine infrastructure from `<asm/machdep.h>`, PS3 LV1 and GPU interfaces, `memblock` allocation, firmware feature support, and PS3-local helpers declared in `platform.h` such as `ps3_sys_manager_*()`, `ps3_os_area_init()`, `ps3_mm_init()`, and IRQ/SMP helpers.

## Integration points
This is the main entry point tying together `smp.c`, `spu.c`, `time.c`, framebuffer or flash drivers, OS-area code, and the PS3 shutdown path. Other drivers consume exported symbols for the firmware version and GPU mutex.

## Risks
Several paths assume hypervisor calls succeed; for example version probing is unchecked and panic falls into an infinite `lv1_pause(1)` loop. Preallocated buffer sizes are fixed early and can waste memory if oversized. The DABR setter masks unsupported bits but still returns only `0` or `-1`, which loses precise LV1 error semantics.

## Test/build signals
`core_initcall(ps3_setup_sysfs)` and the `define_machine(ps3)` registration are the main build/runtime hooks. `CONFIG_FB_PS3`, `CONFIG_PS3_FLASH`, `CONFIG_SMP`, and `CONFIG_KEXEC_CORE` materially change behavior. A successful build/boot should log the PS3 firmware version, create the firmware sysfs node, honor `ps3fb=` and `ps3flash=` boot arguments, and execute PS3-specific power-management operations.
