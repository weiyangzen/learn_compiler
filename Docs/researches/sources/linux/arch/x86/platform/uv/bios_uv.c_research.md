# Research: sources/linux/arch/x86/platform/uv/bios_uv.c

## Purpose
This file provides the UV BIOS runtime-call interface over EFI and exposes a set of UV platform services such as watchlists, memory protection, topology queries, and serial/partition information.

## Important APIs/Data Structures
- `uv_systab_phys` and `uv_systab` represent the UV firmware system table location and mapping.
- `uv_bios_call()` and `uv_bios_call_irqsave()` serialize EFI runtime calls through `__efi_uv_runtime_lock`.
- Exported helpers include `uv_bios_get_sn_info()`, watchlist alloc/free, memory protection changes, reserved-page queries, frequency queries, VGA retargeting, and several `UV_BIOS_EXTRA` object/topology calls.
- `uv_bios_init()` maps and validates the UV systab, including variable-size remapping for newer revisions.

## Control Flow
- Low-level calls first validate the UV systab and then dispatch into `tab->function` via `efi_call_virt_pointer`.
- Interrupt-safe and interruptible wrappers manage locking and IRQ state around firmware calls.
- `uv_bios_init()` obtains the UV systab physical address, maps the header, validates the signature, and remaps the full structure for UV4+ revisions with variable sizes.

## Dependencies
- Depends on EFI runtime support, UV BIOS command definitions, and UV hub metadata.
- Uses Linux semaphores and direct `ioremap` of the UV systab.

## Integration Points
- Supplies exported BIOS-call helpers used by other UV platform code.
- Bridges EFI configuration-table discovery to UV-specific firmware services.

## Risks
- These are firmware runtime calls under EFI locking; failure or corruption here can affect core UV platform features.
- Variable-size systab remapping adds another validation point that must match firmware layout.

## Test/Build Signals
- Built with `CONFIG_X86_UV`.
- Runtime logs report missing or invalid UV systab state and the detected systab revision.
