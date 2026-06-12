# Research: sources/linux/drivers/mtd/nand/raw/denali.h

## Purpose

This header defines the Denali NAND controller register map, bit fields, capability flags, shared data structures, and exported function prototypes consumed by the Denali core and its DT/PCI front ends. It is the contract that lets platform wrappers initialize hardware resources while reusing the common controller implementation in `denali.c`.

## Important APIs/Data Structures

- Register constants cover controller reset, timing, ECC, ONFI parameter registers, feature discovery, interrupt status/enable per bank, ECC error details, DMA controls, and host transfer configuration.
- Interrupt bits include old/new IP distinctions such as `INTR__ECC_UNCOR_ERR`, `INTR__ECC_TRANSACTION_DONE`, `INTR__ECC_ERR`, command completion/failure bits, ready/busy activity, page transfer completion, and erased-page indication.
- `struct denali_chip_sel` stores per-chip-select bank id and cached timing register values.
- `struct denali_chip` embeds `struct nand_chip`, list linkage, chip-select count, and the flexible array of selectors.
- `struct denali_controller` stores the shared NAND controller, device, chip list, clocks, MMIO register/host bases, completion/IRQ state, DMA capability, active bank, bank count, revision, capability flags, ECC caps, and host/DMA callback pointers.
- Public functions are `denali_calc_ecc_bytes`, `denali_chip_init`, `denali_init`, and `denali_remove`.

## Control Flow

This file has no executable control flow beyond preprocessor definitions, but it defines the register-level vocabulary that drives `denali.c`. Front ends fill a `struct denali_controller`, then call `denali_init`; they create `struct denali_chip` instances with one or more `denali_chip_sel` entries and call `denali_chip_init`; cleanup calls `denali_remove`. The core uses register macros to select banks, program timing/ECC, wait for interrupts, perform DMA, and inspect ECC correction status.

## Dependencies

The header depends on Linux bit macros, completions, lists, raw NAND types, spinlock types, and fixed-width integer types. It intentionally includes only shared declarations needed by the Denali implementation and front ends.

## Integration Points

- Included by `denali.c`, `denali_dt.c`, and `denali_pci.c`.
- Capability flags `DENALI_CAP_HW_ECC_FIXUP` and `DENALI_CAP_DMA_64BIT` are set by front ends and interpreted by the core.
- `denali_calc_ecc_bytes` is used by front-end ECC capability declarations.
- `struct denali_controller` is embedded directly in DT private data and allocated directly by the PCI driver.

## Risks

- Many register fields are revision-sensitive; comments note changed encodings for interrupt bits and `ADDR_2_DATA` width.
- Incorrect bit masks or register offsets affect every Denali front end.
- The flexible-array structures require callers to allocate with `struct_size`; under-allocation would corrupt memory.
- The public structure exposes function pointers and mutable runtime fields, so front ends must initialize required fields before calling core entry points.

## Test/Build Signals

- Build validation comes from all Denali translation units compiling against the shared declarations.
- Runtime validation is indirect: correct bank counts, timing setup, ECC status interpretation, DMA enablement, and interrupt handling depend on these definitions matching hardware.
- Front-end probe failures around ECC caps, DMA capability, revision, or bank selection can indicate mismatch between header definitions and hardware behavior.
