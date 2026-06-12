# Research: sources/linux/drivers/misc/ocxl/main.c

## Purpose
Provides the OCXL module entry and exit points. It gates driver loading on architecture TLB invalidation capability, initializes the OCXL character/file layer, and registers the generic OCXL PCI driver.

## Important APIs/Data Structures
The local APIs are `init_ocxl()` and `exit_ocxl()`, registered through `module_init()` and `module_exit()`. It uses the external `ocxl_pci_driver` object and internal `ocxl_file_init()`/`ocxl_file_exit()` helpers declared in `ocxl_internal.h`.

## Control Flow
Module initialization first checks `tlbie_capable`; if unavailable, loading fails with `-EINVAL`. It then initializes file-device infrastructure. PCI driver registration is attempted last, and failure unwinds the file layer. Module exit unregisters the PCI driver before tearing down file infrastructure.

## Dependencies
Depends on PCI core, module infrastructure, `asm/mmu.h` for `tlbie_capable`, and OCXL internal declarations. The actual probe/remove behavior lives in `pci.c`.

## Integration Points
This file is the top-level load boundary for all generic OCXL PCI devices. It coordinates with `pci.c` for PCI matching and with file/sysfs/context code for user-visible AFU devices.

## Risks
The capability check prevents running on systems that cannot perform required TLB invalidations. Init ordering matters: PCI probes may create AFU files, so `ocxl_file_init()` must precede `pci_register_driver()`.

## Test/Build Signals
Build signal is successful module compilation with OCXL enabled. Runtime signals are module load failure on missing `tlbie_capable`, successful registration of the `ocxl` PCI driver, and clean unload without lingering AFU file devices.
