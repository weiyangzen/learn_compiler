# Research: sources/linux/arch/riscv/kernel/vendor_extensions/andes.c

## Purpose
Declares the Linux-known Andes vendor ISA extension set and exposes it as a `riscv_isa_vendor_ext_data_list`.

## Important APIs/Data Structures
- `riscv_isa_vendor_ext_andes[]`: static table containing `xandespmu`.
- `riscv_isa_vendor_ext_list_andes`: published descriptor with `ext_data_count` and `ext_data`.
- Uses `__RISCV_ISA_EXT_DATA()` to bind string/name metadata to `RISCV_ISA_VENDOR_EXT_XANDESPMU`.

## Control Flow
- No runtime logic exists; the file is purely declarative.
- Initialization happens through static data the common vendor-extension layer references.

## Dependencies
- Shared vendor-extension types from `asm/vendor_extensions.h`.
- Andes-specific identifiers from `asm/vendor_extensions/andes.h`.

## Integration Points
- `vendor_extensions.c` inserts `riscv_isa_vendor_ext_list_andes` into the master vendor table when the config is enabled.
- Runtime bitmap population for Andes harts depends on this static extension list existing.

## Risks
- Any mismatch between the extension enum and the string metadata macro would corrupt runtime reporting.
- Because the file is data-only, omissions are easy to miss until runtime feature discovery.

## Test/Build Signals
- Built only when `CONFIG_RISCV_ISA_VENDOR_EXT_ANDES` is enabled.
- Successful linkage into the common vendor-extension registry is the key build signal.
