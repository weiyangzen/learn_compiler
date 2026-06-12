# Research: sources/linux/drivers/iommu/riscv/iommu-bits.h

## Purpose
`iommu-bits.h` is the RISC-V IOMMU architectural register and descriptor definition header. It encodes MMIO register offsets, capability bits, queue layout, device/process context formats, command formats, fault and page-request records, MSI page-table entries, and inline helpers for composing commands.

## Important APIs/Data Structures
- Register definitions cover capabilities, feature control, DDTP, command/fault/page-request queues, interrupt pending/vector state, performance counters, translation-request debug registers, and MSI configuration-table registers.
- Capability and mode enums include interrupt generation settings, DDTP modes, second-stage IOHGATP modes, first-stage FSC/IOSATP modes, fault causes, fault transaction types, and HPM event IDs.
- `struct riscv_iommu_dc` models a device context with translation control, second-stage, first-stage, MSI page-table pointer, and MSI address/pattern fields.
- `struct riscv_iommu_pc` models a process context for PASID/SVA-style translation state.
- `struct riscv_iommu_command` is the 128-bit command queue element used for IOTINVAL, IOFENCE, IODIR, and ATS commands.
- `struct riscv_iommu_fq_record` and `struct riscv_iommu_pq_record` model fault queue and page-request queue records.
- Inline helpers such as `riscv_iommu_cmd_inval_vma()`, `riscv_iommu_cmd_inval_set_addr()`, `riscv_iommu_cmd_inval_set_pscid()`, `riscv_iommu_cmd_iofence()`, and `riscv_iommu_cmd_iodir_*()` initialize command words with the correct opcode, function, and field encodings.

## Control Flow
This file does not execute hardware operations, but it shapes all shared driver control flow. `iommu.c` reads capability bits to choose supported page-table modes and interrupt behavior. Queue allocation and interrupt handling use the queue register offsets and status bits. Device-directory update code writes `struct riscv_iommu_dc` fields and sends invalidation commands using the helper functions. Fault queue processing decodes `struct riscv_iommu_fq_record` headers with the cause and DID masks.

## Dependencies
The header relies on Linux bitfield macros such as `BIT`, `BIT_ULL`, `GENMASK`, and `GENMASK_ULL`, and on fixed-width integer types. Its definitions are consumed by `iommu.h`, `iommu.c`, `iommu-platform.c`, and `iommu-pci.c`.

## Integration Points
It is the shared architecture contract between the RISC-V front-ends and the common implementation. PCI and platform code use capability bits and MSI configuration offsets. The common implementation uses the command helpers, queue bits, and context structures to program hardware. Generic page-table integration maps its selected RISC-V page-table mode into the FSC fields defined here.

## Risks
Incorrect bit positions or field masks directly corrupt hardware programming. Several definitions describe not-yet-fully-used architectural areas such as page requests, ATS, HPM, and MSI page tables, so future feature work must keep command and record encodings consistent. Endianness and packed 64-bit field semantics are sensitive because device contexts and queues are shared with hardware.

## Test/Build Signals
Compile-time signals include successful builds of all RISC-V IOMMU objects and lack of field-prep overflow warnings. Runtime signals include successful queue enablement, DDTP mode selection, device context updates, command completion, and fault-record decoding. Hardware or emulator testing should confirm command helpers generate accepted IOTINVAL, IOFENCE, and IODIR commands.
