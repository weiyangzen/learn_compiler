# Research: sources/linux/arch/x86/boot/startup/efi-mixed.S

## Purpose
Implements the mixed-mode EFI startup path that lets a 64-bit kernel enter from 32-bit EFI firmware and later thunk back into 32-bit EFI services when needed.

## Important APIs/Data Structures
- `efi32_stub_entry` and `efi32_pe_entry` are 32-bit EFI-visible entry points.
- `efi32_startup` creates a temporary 64-bit-capable GDT and page tables, then jumps into the common 64-bit EFI stub entry.
- `__efi64_thunk` and `efi_enter32` provide the reverse path: 64-bit code can far-call back into 32-bit EFI service implementations.
- `efi32_enable_long_mode`, `efi32_call`, and `efi_is64` are local control-state helpers.

## Control Flow
On entry from 32-bit EFI, the stub clears BSS if needed, builds a temporary GDT on the stack, records that this was mixed-mode entry, prepares an identity-mapped page-table set, enables long mode, and far-jumps into the common 64-bit EFI stub. Later, when 64-bit code needs to call back into 32-bit EFI services before `ExitBootServices`, `__efi64_thunk` reshapes arguments and far-calls `efi_enter32`, which disables paging/long mode, invokes the 32-bit service, then reenables long mode and returns.

## Dependencies
Depends on x86 segment, MSR, page-table, and PE/EFI entry conventions, plus symbols such as `efi_stub_entry` supplied by the wider EFI stub.

## Integration Points
This is the compatibility glue that lets one kernel image support 32-bit EFI firmware while still running a 64-bit kernel proper. `header.S` advertises the compatibility entry metadata that points into this file.

## Risks
Mixed-mode thunking is fragile because it temporarily disables paging and long mode while trusting firmware-supplied descriptor state. Any mismatch in GDT layout, page tables, or calling convention would likely fail before useful diagnostics exist.

## Test/Build Signals
Build signal is successful mixed 32/64 assembly under `CONFIG_EFI_MIXED`. Runtime signal is that a 64-bit kernel can boot from 32-bit EFI and still use pre-exit EFI services when required.
