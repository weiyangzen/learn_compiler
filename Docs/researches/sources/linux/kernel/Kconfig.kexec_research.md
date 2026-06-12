# Research: sources/linux/kernel/Kconfig.kexec

## Purpose

`Kconfig.kexec` defines configuration symbols for kexec, kexec file loading, image signature verification, crash dump kernels, crash hotplug updates, encrypted crash dump key persistence, and related tests.

## Important APIs and Data Structures

- Core internal symbols include `CRASH_RESERVE`, `VMCORE_INFO`, `KEXEC_CORE`, `KEXEC_ELF`, and `HAVE_IMA_KEXEC`.
- User-visible features include `KEXEC`, `KEXEC_FILE`, `KEXEC_SIG`, `KEXEC_SIG_FORCE`, `KEXEC_JUMP`, `CRASH_DUMP`, `CRASH_DM_CRYPT`, `CRASH_DUMP_KUNIT_TEST`, `CRASH_HOTPLUG`, and `CRASH_MAX_MEMORY_RANGES`.
- Architecture capability gates include `ARCH_SUPPORTS_KEXEC`, `ARCH_SUPPORTS_KEXEC_FILE`, `ARCH_SUPPORTS_KEXEC_SIG`, `ARCH_SUPPORTS_KEXEC_SIG_FORCE`, `ARCH_SUPPORTS_KEXEC_JUMP`, `ARCH_SUPPORTS_CRASH_DUMP`, and crash hotplug support symbols.

## Control Flow

Kconfig dependency resolution selects common infrastructure when user-visible features are enabled. `KEXEC` and `KEXEC_FILE` select `KEXEC_CORE`; crash dump support depends on `KEXEC_CORE` and selects `VMCORE_INFO` plus `CRASH_RESERVE`. Signature verification options are layered on top of `KEXEC_FILE` and architecture/image-format support.

## Dependencies

The file depends heavily on architecture support declarations, crypto/hash support, PE signature verification support, EFI for ARM image verification, device-mapper crypt support, key retention, configfs, memory/CPU hotplug, and KUnit for crash dump tests.

## Integration Points

The kernel `Makefile` maps these symbols to objects such as `kexec_core.o`, `kexec.o`, `kexec_file.o`, `kexec_elf.o`, `crash_core.o`, `crash_reserve.o`, `vmcore_info.o`, `elfcorehdr.o`, and crash dump dm-crypt support. Userspace integration is through `kexec_load()`, `kexec_file_load()`, kdump tooling, `/proc/vmcore`, and crash-related sysfs/configfs surfaces.

## Risks

The symbols expose sensitive reboot/crash paths and signature policy. Allowing unsigned `kexec_file_load()` images when `KEXEC_SIG_FORCE` is disabled is intentional but security-sensitive. Crash hotplug and `CRASH_MAX_MEMORY_RANGES` must size elfcorehdr data correctly or dump kernels can miss memory. `CRASH_DM_CRYPT_CONFIGS` uses `def_tristate` because `CONFIGFS_FS` must be built-in, which is a subtle build dependency.

## Test and Build Signals

Build signals include object inclusion from the Makefile and successful combinations of architecture gates, signature verification, and crash dump support. Runtime signals include successful kexec load/execute, rejected invalid signatures when enforced, valid vmcore generation after crash, hotplug elfcorehdr updates, and KUnit results when `CRASH_DUMP_KUNIT_TEST` is enabled.
