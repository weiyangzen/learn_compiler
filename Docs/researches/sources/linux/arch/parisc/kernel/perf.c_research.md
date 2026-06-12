# Research: sources/linux/arch/parisc/kernel/perf.c

## Purpose
`perf.c` is the legacy PA-RISC performance counter driver for older "intrigue" interfaces on PCX-U and PCX-W family CPUs. It exposes a misc device that lets privileged users select a prebuilt hardware counter image, start and stop the counters, and read back four synthesized counter values.

## Important APIs/Data Structures
The file's central data structure is `struct rdr_tbl_ent`, which describes each remote diagnose register's bit width, number of 64-bit words, and write-mask offset. Global state includes `perf_processor_interface`, `perf_enabled`, `perf_lock`, `cpu_device`, the RDR write-order arrays `perf_rdrs_W` and `perf_rdrs_U`, the RDR description tables, and the bitmask tables used to merge writable fields. The public interface is a misc device named by `PA_PERF_DEV` with `open`, `write`, `ioctl`, and `release` handlers. Assembly helpers from `perf_asm.S` provide the actual shift-in/shift-out and enable/disable operations.

## Control Flow
`perf_init` runs at device-init time, identifies the supported CPU family, selects the right interface and bitmask table, registers the misc device, optionally patches images, and records CPU 0's HPA device. Opening the device is serialized by `perf_lock`, allowing only one active user. `perf_write` accepts a 32-bit image selector from userspace, validates privilege, interface family, and image index, and then calls `perf_config`. That configuration path stops counters, downloads the chosen image through `perf_write_image`, and restarts counting. `PA_PERF_ON`, `PA_PERF_OFF`, and `PA_PERF_VERSION` are served by `perf_ioctl`; the OFF path stops counters, extracts four 32-bit values from the relevant RDR image layout, clears/rewrites the underlying counters, and copies results back to userspace. Supporting helpers handle RDR metadata lookup, multiword shift-in assembly reads, full-register clears, image/RUNWAY programming, and RDR writes.

## Dependencies
The file depends on PA-RISC CPU identification, HPA/Runway access, the static image tables in `perf_images.h`, and the low-level assembly routines in `perf_asm.S`. It also uses miscdevice registration, user-copy helpers, and capability checks (`perfmon_capable()`). The implementation is intentionally tied to legacy CPU interfaces and does not serve the modern `perf_event` subsystem.

## Integration Points
The driver integrates with userspace via a misc character device and PA-RISC-specific ioctls. Internally it bridges three hardware layers: RDR programming through `perf_asm.S`, image payload selection through `perf_images.h`, and extra Runway register programming through MMIO on the CPU device's HPA. It is largely independent of the newer `perf_event.c` support.

## Risks
This code is old, hardware-specific, and lightly abstracted. It only supports one user at a time and effectively assumes CPU 0, which is a functional limitation on SMP systems. The file contains visible debugging `printk`s and a disabled `perf_patch_images` block, both of which suggest maintenance debt. Counter extraction is layout-specific bit slicing; if the image format or RDR definitions drift, the returned counts will be wrong without any type-level protection.

## Test/Build Signals
Build signals include successful miscdevice registration on supported CPUs and correct resolution of the external assembly/image symbols. Runtime signals are the boot log enabling message, successful privileged open/write/ioctl sequences from userspace, and stable counter values when running known workloads. Unsupported CPUs should fail cleanly with `-ENODEV`. Because the interface is bespoke, practical validation requires real PA-RISC hardware or an emulator with functioning intrigue support.
