# Research: sources/linux/arch/x86/platform/pvh/enlighten.c

## Purpose
This file prepares x86 `boot_params` for PVH guests, translating Xen PVH start information and memory maps into the standard x86 boot protocol structures expected by later kernel startup code.

## Important APIs/Data Structures
- `pvh_bootparams` and `pvh_start_info` are `__initdata` globals preserved across early startup clearing.
- `init_pvh_bootparams()` populates E820, cmdline, initrd, loader version, and ACPI RSDP fields.
- Weak hooks `mem_map_via_hcall()` and `xen_pvh_init()` allow Xen-specific overrides.
- `xen_prepare_pvh()` is the main entry routine called from the assembly PVH head.

## Control Flow
- `xen_prepare_pvh()` verifies the magic, zeroes `pvh_bootparams`, performs any hypervisor-specific init, and then populates boot params.
- E820 comes either from the `hvm_start_info` memmap table or, for Xen guests on older metadata, from the hypercall override.
- The code appends the ISA reserved range when there is room, copies cmdline and first module as initrd, and sets protocol/version fields.

## Dependencies
- Depends on Xen PVH start-info structures, x86 bootparam structures, and E820 constants.
- Relies on weak overrides supplied by Xen-specific code when needed.

## Integration Points
- Bridges the PVH hypervisor ABI to the standard `startup_32`/`startup_64` boot parameter contract.

## Risks
- This code runs before normal kernel setup and must avoid `.bss` assumptions.
- Incorrect translation of the memory map or loader metadata would derail subsequent x86 boot.

## Test/Build Signals
- Built with `CONFIG_PVH`.
- Failure paths use `xen_raw_printk()` plus `BUG()`, signaling that correctness is mandatory for boot.
