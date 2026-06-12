# Research: sources/linux/arch/arm/kernel/head-common.S

## Purpose
Provides shared early-boot assembly helpers for validating boot data, switching from physical to virtual execution, looking up processor descriptors, and printing fatal startup errors.

## Important APIs/Data Structures
Exports `__vet_atags`, `__mmap_switched`, `lookup_processor_type`, `__lookup_processor_type`, and error stubs like `__error_lpae`, `__error_p`, and `__error`. Uses machine descriptor tables, processor info tables, and early boot data symbols consumed by `head.S`/`head-nommu.S`.

## Control Flow
`__vet_atags` validates whether `r2` looks like an ATAG list or DTB pointer and clears it otherwise. `__mmap_switched` finalizes the move into the virtual-mapped kernel and transfers control into C setup code. Processor lookup scans the `proc_info_list` table for a MIDR/mask match. Error helpers print minimal strings and loop forever.

## Dependencies
Depends on assembler utilities, processor-info tables emitted elsewhere, and optional early debug output support.

## Integration Points
Included directly by both MMU and NOMMU startup files, giving them a common processor-identification and boot-data-validation layer.

## Risks
This is first-stage boot code with no recovery path. Processor misidentification or bad boot-data validation can stop the kernel before C initialization.

## Test/Build Signals
Main signals are successful early boot progression and meaningful low-level error strings when startup fails.
