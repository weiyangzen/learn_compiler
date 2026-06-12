# Research: sources/linux/arch/x86/include/uapi/asm/setup_data.h

## Purpose
Defines the extensible x86 boot `setup_data` chain ABI used to carry optional boot-time payloads beyond the fixed zeropage fields.

## Important APIs/Data Structures
Important structures are `setup_data`, `setup_indirect`, `boot_e820_entry`, `jailhouse_setup_data`, `ima_setup_data`, and `kho_data`. Important constants are the `SETUP_*` type values and `SETUP_INDIRECT`.

## Control Flow
Bootloaders or kexec producers create a linked list of `setup_data` nodes, optionally with indirect payload descriptors. Early x86 boot code walks the chain, switches on `type`, and consumes entries such as extended E820 maps, DTBs, EFI blobs, Jailhouse metadata, IMA buffers, or kexec handover objects.

## Dependencies
Includes `linux/types.h` and is directly referenced by `bootparam.h`.

## Integration Points
Extends the x86 boot protocol without changing the fixed `boot_params` layout, making it a key ABI for evolving boot-time feature handoff.

## Risks
Incorrect lengths, addresses, or type values can break early boot parsing or cause the kernel to trust invalid physical pointers. Because the chain is bootloader-provided, layout robustness matters.

## Test/Build Signals
Build signal is successful inclusion by x86 boot code. Runtime signal is correct parsing of optional setup-data payloads during boot or kexec transitions.
