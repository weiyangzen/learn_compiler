# Research: sources/linux/arch/x86/include/uapi/asm/bootparam.h

## Purpose
Defines the x86 boot protocol’s core data structures, especially `setup_header` and the zeropage `boot_params`, which are the primary handoff records from bootloader to kernel.

## Important APIs/Data Structures
Critical APIs/data structures are `struct setup_header`, `struct boot_params`, `struct efi_info`, `struct olpc_ofw_header`, `struct sys_desc_table`, the `E820_MAX_ENTRIES_ZEROPAGE` limit, boot flags like `LOADED_HIGH`, `KASLR_FLAG`, `CAN_USE_HEAP`, and `enum x86_hardware_subarch`.

## Control Flow
The bootloader populates `boot_params` and the packed `setup_header`, then transfers control to the kernel. Later x86 early boot code reads the zeropage for screen information, APM/IST data, ACPI RSDP, EFI metadata, setup-data chains, command line pointers, memory map entries, and subarchitecture routing decisions.

## Dependencies
Includes `setup_data.h`, core Linux type headers, screen/APM/EDD types, `asm/ist.h`, and EDID definitions. It is a central dependency for x86 boot code and bootloaders.

## Integration Points
Integrates bootloaders, firmware, kexec, ACPI/EFI discovery, memory-map transfer, and subarchitecture entry routing into one stable x86 boot ABI.

## Risks
This is a critical ABI surface. Field offsets and packing must remain exact because external bootloaders write these structures directly. Errors here break boot, memory map interpretation, EFI handoff, or command-line/setup-data discovery.

## Test/Build Signals
Build signal is successful compilation of x86 boot code and UAPI headers. Runtime signal is successful bootloader handoff across BIOS, EFI, kexec, and Xen PV boot paths, including correct E820 and setup-data parsing.
