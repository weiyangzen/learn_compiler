# Research: sources/linux/arch/riscv/kernel/vendor_extensions/sifive.c

## Purpose
Declares the set of SiFive vendor ISA extensions recognized by Linux and publishes them through a shared descriptor.

## Important APIs/Data Structures
- `riscv_isa_vendor_ext_sifive[]`: descriptor array for `xsfvfnrclipxfqf`, `xsfvfwmaccqqq`, `xsfvqmaccdod`, and `xsfvqmaccqoq`.
- `riscv_isa_vendor_ext_list_sifive`: `struct riscv_isa_vendor_ext_data_list` wrapper.

## Control Flow
- Pure static data; runtime consumers read this table through the exported descriptor.

## Dependencies
- Common vendor-extension headers and SiFive-specific extension identifiers.
- Used by the paired hwprobe source for user-space capability reporting.

## Integration Points
- Common vendor registry includes this list when `CONFIG_RISCV_ISA_VENDOR_EXT_SIFIVE` is enabled.
- Per-hart vendor bitmap maintenance elsewhere depends on this array ordering and extension IDs.

## Risks
- Multi-entry vendor tables increase the chance of enum ordering or naming drift across headers and UAPI exposure.

## Test/Build Signals
- Compiled conditionally by the vendor-extension Makefile.
- Link success with both common registry and hwprobe code is the practical build signal.
