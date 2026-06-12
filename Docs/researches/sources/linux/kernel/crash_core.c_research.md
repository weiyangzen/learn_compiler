# Research: sources/linux/kernel/crash_core.c

## Purpose
This file contains core crash-kernel and crash-dump support: deciding when to enter crash kexec, building ELF64 vmcore headers, excluding memory ranges, shrinking reserved crash memory, saving CPU crash notes, and updating loaded crash images for CPU or memory hotplug.

## Important APIs and Data Structures
- `crash_notes` is per-CPU note storage for register state at crash time.
- `kimage_crash_copy_vmcoreinfo()` allocates a protected crash-memory copy of vmcoreinfo for kdump images.
- `kexec_should_crash()`, `kexec_crash_loaded()`, `crash_kexec()`, and `__crash_kexec()` implement crash-kexec entry decisions and execution.
- `crash_prepare_elf64_headers()` builds PT_NOTE and PT_LOAD headers for vmcore consumption.
- `crash_exclude_mem_range()` removes or splits ranges in `struct crash_mem`.
- `crash_get_memory_size()` and `crash_shrink_memory()` expose reserved crash memory sizing and shrinking.
- `crash_save_cpu()` writes ELF PRSTATUS notes for a CPU.
- Under `CONFIG_CRASH_HOTPLUG`, `crash_handle_hotplug_event()` updates crash image segments on CPU/memory changes.

## Control Flow
Crash entry checks `panic_try_start()` so only the winning panic CPU runs `__crash_kexec()`. That path locks kexec state, saves registers and vmcoreinfo, calls architecture crash shutdown, waits for crashkernel CMA DMA if configured, and jumps to the crash image. ELF header preparation allocates a vmalloc buffer, emits one CPU note header per possible CPU, one vmcoreinfo note, an optional kernel mapping PT_LOAD, and one PT_LOAD per memory range.

`crash_exclude_mem_range()` iterates sorted ranges, clamps the excluded interval to each overlap, deletes fully covered ranges, trims edge overlaps, and splits interior overlaps if capacity allows. Hotplug events are serialized with a crash-specific mutex plus the kexec lock, locate the elfcorehdr segment if needed, temporarily unprotect crash memory, call the architecture update hook, and reprotect it.

## Dependencies
The file depends on kexec image state and locks, panic serialization, architecture hooks (`machine_crash_shutdown()`, `machine_kexec()`, crash register setup, crash hotplug update, crash resource protection), vmcoreinfo, memblock/crash resources from reservation code, RCU crash CPU reporting, ELF core definitions, memory hotplug notifiers, and cpuhp state registration.

## Integration Points
Panic/oops paths call `crash_kexec()` or use `kexec_should_crash()`. Kexec file loading uses vmcoreinfo copying and ELF header construction. Sysfs or kexec tooling can observe or shrink reserved crash memory through exported helpers. Memory hotplug and CPU hotplug events update crash images when `CONFIG_CRASH_HOTPLUG` and image support are enabled. `crash_core_test.c` directly targets `crash_exclude_mem_range()`.

## Risks
Crash paths execute after severe failures, so locking and memory access must be minimal and robust. Updating protected crash memory requires correct unprotect/protect pairing. `crash_exclude_mem_range()` assumes sorted ranges and sufficient capacity for splits; a missed `-ENOMEM` path can corrupt vmcore memory maps. CMA crash reservations require a fixed delay to reduce pending DMA risk before entering the crash kernel.

## Test and Build Signals
`CONFIG_CRASH_DUMP`, `CONFIG_KEXEC_CORE`, `CONFIG_CRASH_HOTPLUG`, `CONFIG_MEMORY_HOTPLUG`, and `CONFIG_HOTPLUG_CPU` drive build coverage. The strongest local test signal is the KUnit suite in `crash_core_test.c` for range exclusion. Runtime validation includes loading a crash kernel, triggering controlled crash/kdump, memory/CPU hotplug with crash hotplug enabled, and checking generated vmcore ELF headers.
