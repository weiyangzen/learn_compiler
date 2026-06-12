# Research: sources/linux/arch/x86/xen/efi.c

## Purpose
Builds a Xen-backed EFI view for x86 guests, mainly Dom0/PVH contexts where Xen exposes EFI firmware information through platform hypercalls instead of direct firmware access.

## Important APIs/Data Structures
- `efi_systab_xen`: synthetic EFI system table populated from Xen firmware info.
- `xen_efi_probe()`: queries configuration table, vendor, EFI version, and runtime version using `XENPF_firmware_info`.
- `xen_efi_get_secureboot()`: derives secure boot state and checks the shim `MokSBStateRT` override.
- `xen_efi_init(struct boot_params *)`: wires the synthetic EFI table into boot parameters and EFI flags.

## Control Flow
`xen_efi_init()` calls `xen_efi_probe()`. If Xen reports EFI support, the code enables Xen EFI runtime support, fills the synthetic system table, stamps boot parameters with a `"Xen"` loader signature, queries secure boot state, and marks EFI boot/paravirt/64-bit flags. If the probe fails or the domain is not initial, the function exits quietly.

## Dependencies
- Xen platform hypercalls and Xen EFI runtime setup helpers.
- Generic EFI services, boot parameters, and secure boot helpers.

## Integration Points
- Called from Xen PV and PVH boot flows.
- Supplies EFI context to later generic x86 EFI code, including secure boot consumers.
- Dom0 VGA/console and firmware handling paths depend on the same Xen firmware interface family.

## Risks
- The implementation trusts Xen-provided firmware metadata; malformed or partial hypercall responses degrade EFI visibility.
- Secure boot state can differ from raw firmware state because the code intentionally honors shim insecure mode.

## Test/Build Signals
- Built only when `CONFIG_XEN_EFI` is enabled.
- Runtime signals include secure-boot logging and whether EFI flags/boot parameters are populated during Xen boot.
