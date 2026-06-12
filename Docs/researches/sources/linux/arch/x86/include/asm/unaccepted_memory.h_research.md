# Research: sources/linux/arch/x86/include/asm/unaccepted_memory.h

## Purpose
Defines the x86 memory-acceptance helper for confidential-computing guests and a small EFI accessor for the firmware-provided unaccepted-memory table.

## Important APIs/Data Structures
The two exported inlines are `arch_accept_memory(phys_addr_t start, phys_addr_t end)` and `efi_get_unaccepted_table()`. `arch_accept_memory()` selects between `tdx_accept_memory()` and `snp_accept_memory()` based on CPU/platform attributes, while `efi_get_unaccepted_table()` returns `struct efi_unaccepted_memory *` or `NULL`.

## Control Flow
When memory needs to be accepted, `arch_accept_memory()` first checks for `X86_FEATURE_TDX_GUEST`, then for `CC_ATTR_GUEST_SEV_SNP`, and panics if neither platform-specific path applies. EFI table access is a simple guard: if `efi.unaccepted` is invalid, return `NULL`; otherwise translate the physical address with `__va()`.

## Dependencies
It depends on `linux/efi.h`, `asm/tdx.h`, and `asm/sev.h`, and semantically on the confidential-computing platform helpers and CPU feature detection. The code also assumes `panic()` and `__va()` are available in the including context.

## Integration Points
This header plugs into boot-time or hotplug memory-init paths in TDX and SEV-SNP guests. The EFI table accessor feeds any code that needs to enumerate or track ranges of unaccepted memory described by firmware.

## Risks
The helper panics on unknown platforms instead of failing softly, which is appropriate for a low-level acceptance contract but high impact if detection is wrong. It also assumes the acceptance backend fully handles the given range and that EFI's unaccepted table address maps cleanly into the kernel virtual address space.

## Test/Build Signals
Build signal comes from TDX and SEV support being present. Runtime validation is platform-specific: TDX guests should successfully accept memory through `tdx_accept_memory()`, SNP guests through `snp_accept_memory()`, and EFI systems should expose a sane unaccepted-memory table when firmware advertises one.
