# Research: sources/linux/arch/s390/include/asm/kexec.h

## Purpose
Defines s390-specific kexec and kdump limits, load metadata, relocation hooks, and crash-kernel protection interfaces.

## Important APIs/data structures
Important constants include `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CRASH_MEM_ALIGN`, and `KEXEC_ARCH`. Key types and APIs are `struct s390_load_data`, `struct kimage_arch`, `s390_verify_sig()`, `kexec_file_add_components()`, `arch_kexec_do_relocs()`, `arch_kexec_apply_relocations_add()`, and crash-kernel hooks such as `arch_kexec_protect_crashkres()`.

## Control flow
The header models both classic and file-based kexec: image loading accumulates segment size and parameter/report state in `s390_load_data`, relocation helpers adjust addresses, and crash-dump builds additionally protect and later free reserved ranges. `crash_setup_regs()` is a no-op stub here because register capture is handled elsewhere.

## Dependencies
Depends on page/setup/processor definitions, generic kexec structures, and `struct ipl_report` from the IPL domain.

## Integration points
Bridges kexec core, secure-load signature verification, IPL report generation, purgatory relocation, and crash-kernel memory management. It is also closely related to s390 reboot and dump flows defined in `asm/ipl.h`.

## Risks
Memory-limit constants and alignment requirements are architecture-sensitive; mistakes can make a loaded image unreachable at reboot time. The split between normal kexec, kexec_file, and kdump paths also means config-specific breakage is easy to miss.

## Test/build signals
Signals come from successful `kexec -l/-e`, kexec_file loading, signed-image verification, and kdump boot paths on s390. Link-time coverage depends on `CONFIG_KEXEC_FILE` and `CONFIG_CRASH_DUMP`.
