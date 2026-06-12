# Research: sources/linux/arch/x86/boot/compressed/mem.c

## Purpose
This file initializes early support for EFI “unaccepted memory” in the compressed boot environment and provides the architecture-specific memory-acceptance hook for TDX and SEV-SNP guests.

## Important APIs/Data Structures
- Public functions: `void arch_accept_memory(phys_addr_t start, phys_addr_t end)` and `bool init_unaccepted_memory(void)`.
- Internal helper: `early_is_tdx_guest()`.
- Uses `struct efi_unaccepted_memory` and the GUID `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID`.

## Control Flow
- `early_is_tdx_guest()` caches a direct CPUID-based TDX detection result because EFI stub users may call memory acceptance before the normal decompressor TDX detection runs.
- `arch_accept_memory()` dispatches to `tdx_accept_memory()` for TDX guests, `snp_accept_memory()` for SEV-SNP guests, and fatally errors otherwise.
- `init_unaccepted_memory()` checks for an EFI environment, locates the EFI config table, searches for the unaccepted-memory vendor table by GUID, validates version `1`, and stores the discovered table into `unaccepted_table`.

## Dependencies
- Depends on `error.h`, `misc.h`, `tdx.h`, `sev.h`, `efi.h`, and shared TDX constants from `<asm/shared/tdx.h>`.
- Uses EFI config-table helpers from `efi.c`.

## Integration Points
- The object is included only when `CONFIG_UNACCEPTED_MEMORY` is enabled.
- EFI stub and decompressor memory-management code can call `arch_accept_memory()` after `unaccepted_table` initialization.
- Guest-type-specific backends are delegated to TDX and SEV support code outside this file.

## Risks
- The file is on a critical path for confidential-computing guests; wrong guest detection or wrong table parsing can make the kernel fail before decompression completes.
- Unsupported environments are treated as fatal in `arch_accept_memory()`, which is correct for current callers but strict.
- The unaccepted-memory table version check is narrow by design; future firmware revisions would require coordinated updates.

## Test/Build Signals
- Build signal is inclusion under `CONFIG_UNACCEPTED_MEMORY`.
- Runtime signals include successful boot on TDX and SEV-SNP systems that require memory acceptance and correct rejection of unsupported environments.
