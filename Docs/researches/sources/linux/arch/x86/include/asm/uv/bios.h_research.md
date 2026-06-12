# Research: sources/linux/arch/x86/include/asm/uv/bios.h

## Purpose
Defines the firmware-facing ABI for SGI/HPE UV systems, including BIOS command IDs, return codes, UV system-table layout, firmware topology/memory descriptors, and the exported kernel wrappers used to query or control UV platform state.

## Important APIs/Data Structures
Key enums and constants are `enum uv_bios_cmd`, `UV_BIOS_EXTRA*`, BIOS status codes, `enum uv_memprotect`, and the UV system-table version/type constants. Important structures are `struct uv_gam_parameters`, `struct uv_gam_range_entry`, `struct uv_arch_type_entry`, `struct uv_systab`, `struct uv_bios_hub_info`, `struct uv_bios_port_info`, and `union partition_info_u`. Exported firmware-call wrappers include `uv_bios_get_sn_info()`, `uv_bios_freq_base()`, `uv_bios_change_memprotect()`, `uv_bios_get_master_nasid()`, `uv_bios_get_geoinfo()`, `uv_bios_get_pci_topology()`, `uv_bios_init()`, and others.

## Control Flow
Early UV platform initialization locates `uv_systab`, validates its signature/versioning, and uses its EFI runtime callback to issue firmware operations through the wrapper functions declared here. Later runtime consumers can query serial-number and partition data, enumerate objects and ports, change memory protection, install heaps, or fetch topology/geography data through the same mediated BIOS-call layer.

## Dependencies
The header depends on `linux/efi.h`, `linux/rtc.h`, errno values, and EFI calling conventions via `__efiapi`. It also relies on the UV firmware contract for the system-table structure and callback semantics.

## Integration Points
It is the primary interface between the x86 UV kernel support and UV firmware. UV topology, memory-protection handling, proc/sysfs exposure, PCI topology enumeration, and partition metadata all integrate through the declarations in this file.

## Risks
This header describes a firmware ABI, so version skew is a major risk. The flexible `uv_systab` entries, version-specific layout changes, and EFI runtime locking requirements mean incorrect parsing or unlocked runtime calls could break platform discovery or introduce hard-to-debug firmware interaction failures.

## Test/Build Signals
Build success requires EFI and UV support symbols to line up. Runtime validation comes from `uv_bios_init()`, successful retrieval of the UV system table, sane partition/serial/frequency data, and working BIOS-mediated topology or memory-protection operations on actual UV hardware.
