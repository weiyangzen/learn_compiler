# Research: sources/linux/arch/riscv/kernel/vmcore_info.c

## Purpose
Publishes RISC-V-specific address-space and paging metadata into vmcoreinfo so crash dump tooling can interpret kernel memory layout after a crash.

## Important APIs/Data Structures
- `get_satp_value()`: small helper returning `CSR_SATP`.
- `arch_crash_save_vmcoreinfo()`: appends the architecture-specific vmcoreinfo fields.
- Uses `VMCOREINFO_NUMBER()` and `vmcoreinfo_append_str()` to emit numeric metadata.

## Control Flow
- Emits always-available values such as `phys_ram_base`, `PAGE_OFFSET`, `VMALLOC_END`, `KERNEL_LINK_ADDR`, `va_kernel_pa_offset`, KASLR offset, and current `satp`.
- Under `CONFIG_MMU`, emits `VA_BITS`, `VMEMMAP_START`, `VMEMMAP_END`, and on 64-bit kernels the module range.

## Dependencies
- Generic vmcore info helpers and pagemap definitions.
- Architectural globals/macros like `kernel_map.va_kernel_pa_offset`, `kaslr_offset()`, and address-range constants.

## Integration Points
- Consumed by crash analysis tools parsing vmcoreinfo strings from dump data.
- Mirrors linker and MMU layout decisions defined elsewhere, especially the kernel link address and virtual memory ranges.

## Risks
- Crash tooling depends on exact field names; renaming or omitting entries can break postmortem analysis.
- Values reflect the live kernel configuration and current SATP, so stale or partially initialized state during crash handling could reduce dump usefulness.

## Test/Build Signals
- Built as part of the RISC-V kernel crash/vmcore path.
- There are no local assertions; usefulness is validated indirectly by crash dump tooling successfully decoding memory layout.
