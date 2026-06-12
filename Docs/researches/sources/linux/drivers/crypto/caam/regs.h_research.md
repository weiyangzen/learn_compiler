# Research: sources/linux/drivers/crypto/caam/regs.h

## Purpose
- Defines the CAAM register-level software view: endian-aware MMIO helpers, DMA address conversion helpers, job-ring entry helpers, and large register block layouts for the controller, job rings, assurance block, queue interface, and DECO engines.

## Important APIs/Data Structures
- `wr_reg32()`, `rd_reg32()`, `clrsetbits_32()`, `wr_reg64()`, and `rd_reg64()` are the core MMIO accessors and hide BE/LE plus i.MX 64-bit register quirks.
- `cpu_to_caam*()`, `caam*_to_cpu()`, `cpu_to_caam_dma*()`, and `caam_dma*_to_cpu()` translate scalar and DMA values using `caam_little_end`, `caam_imx`, and `caam_ptr_sz`.
- `jr_outentry_*()` and `jr_inpentry_set()` encode the software view of job-ring input and output entries.
- The large structs (`caam_ctrl`, `caam_job_ring`, `caam_perfmon`, `caam_queue_if`, `caam_deco`) map hardware blocks into C layout.

## Control Flow
- Header-only file: callers invoke inline helpers to perform register reads, writes, and ring entry extraction.
- Runtime behavior is data-driven through the global platform flags `caam_little_end`, `caam_imx`, and `caam_ptr_sz`.
- The rest of the file is declarative register/bitfield layout used by other CAAM drivers.

## Dependencies
- Uses Linux MMIO and endian helpers from `<linux/io.h>`, `<linux/io-64-nonatomic-hi-lo.h>`, `<linux/bitops.h>`, and `<linux/types.h>`.
- Relies on external globals declared elsewhere in the CAAM subsystem.

## Integration Points
- Included by CAAM control, job-ring, and scatter/gather helpers in this driver family.
- The job-ring helpers and register block structs are the contract between CAAM descriptor code and the actual MMIO register map.

## Risks
- Endian and 32-bit/64-bit access semantics are hardware-specific; misuse can corrupt descriptors or misprogram reset and ring registers.
- The header hardcodes register layout assumptions for multiple CAAM generations, so incorrect era/platform matching can silently break runtime behavior.

## Test/Build Signals
- Compile-time signal: every CAAM source that includes `regs.h` depends on these structs and helpers type-checking cleanly.
- Runtime signal: successful ring bring-up, descriptor completion, and controller reset behavior all depend on these helpers working correctly.
