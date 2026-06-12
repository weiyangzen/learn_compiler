# Research: sources/linux/arch/x86/platform/efi/efi_64.c

## Purpose
`efi_64.c` is the 64-bit x86 EFI runtime backend. It allocates a dedicated EFI page-table hierarchy, builds identity and virtual mappings, supports mixed 32/64-bit thunking, and wraps actual runtime service calls with the required MM, FPU, and CPU-state transitions.

## Important APIs/data structures
- `efi_mm`: dedicated address space used for EFI runtime calls.
- `efi_alloc_page_tables()`, `efi_setup_page_tables()`, `efi_map_region()`, and `efi_map_region_fixed()`: page-table and VA-map construction.
- `efi_enter_mm()` / `efi_leave_mm()`: temporary MM switch helpers.
- Mixed-mode thunk wrappers such as `efi_thunk_get_variable()` and `efi_thunk_set_variable()`.
- `efi_runtime_lock`: serializes runtime variable and reset operations.

## Control flow
Initialization allocates page-table roots, mirrors low kernel mappings needed for arguments, identity-maps runtime and workaround regions, assigns descending EFI virtual addresses, and then calls `SetVirtualAddressMap()` natively or via mixed-mode thunking. After entry to virtual mode, the file installs either native runtime ops or thunked ones, then tightens runtime page permissions using EFI memory attributes. Runtime calls switch into `efi_mm`, optionally disable LASS, bracket firmware execution with FPU/speculation guards, and serialize variable access under a spinlock.

## Dependencies
It depends on core MM/page-table APIs, EFI memory-attribute handling, SEV/guest-encryption helpers, temporary-mm support, low-level assembly thunk code, and a large slice of generic EFI runtime infrastructure.

## Integration points
This is the main 64-bit implementation consumed by `efi.c`. It also integrates with mixed-mode firmware through `efi_thunk_64.S` and with native runtime wrappers through `arch_efi_call_virt`.

## Risks
The file mixes paging, security attributes, identity mappings, firmware quirks, and mixed-width ABI bridging. Bugs here can break boot, runtime variables, suspend/reboot paths, or firmware security assumptions.

## Test/build signals
Signals include successful `SetVirtualAddressMap()`, optional EFI page-table dumps, and functioning runtime services. Mixed-mode activation depends on `CONFIG_EFI_MIXED`.
