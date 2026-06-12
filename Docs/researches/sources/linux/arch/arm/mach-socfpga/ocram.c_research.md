# Research: sources/linux/arch/arm/mach-socfpga/ocram.c

## Purpose
This file initializes OCRAM ECC support for legacy and Arria10 SoCFPGA variants. It handles both simple enable/clear sequences and the more complex Arria10 hardware-assisted memory initialization needed before ECC can be safely enabled.

## Important APIs/Data Structures
Key interfaces are `socfpga_init_ocram_ecc()` and `socfpga_init_arria10_ocram_ecc()`. Supporting helpers `ecc_set_bits()`, `ecc_clear_bits()`, `ecc_test_bits()`, and `altr_init_memory_port()` encapsulate repeated MMIO operations and the Arria10 initialization wait loop.

## Control Flow
The legacy path maps the OCRAM ECC block, clears pending interrupts, enables ECC, and unmaps. The Arria10 path checks that `sys_manager_base_addr` exists, maps the ECC block, masks OCRAM ECC interrupts, disables ECC, uses the hardware init block to initialize memory and ECC state while polling for completion, clears pending status, then re-enables ECC and unmasks interrupts.

## Dependencies
It depends on DT nodes for the OCRAM ECC blocks, `sys_manager_base_addr` from `socfpga.c`, MMIO ordering primitives like `wmb()`, and the optional EDAC build configuration. The Arria10 sequence is tightly bound to the documented ECC controller register model.

## Integration Points
`socfpga.c` invokes the relevant initializer during platform IRQ setup when OCRAM EDAC is enabled. It complements `l2_cache.c` by covering the OCRAM side of ECC bring-up.

## Risks
This file manipulates ECC enable state around live memory initialization, so ordering errors can corrupt or falsely flag OCRAM contents. The Arria10 watchdog-style polling loop is another risk because a stuck controller returns `-EBUSY` and leaves ECC disabled.

## Test/Build Signals
Build signals include successful linkage with DT and MMIO helpers. Runtime validation is clean OCRAM ECC enablement, successful Arria10 memory-port initialization, and no unexpected ECC fault storms.
