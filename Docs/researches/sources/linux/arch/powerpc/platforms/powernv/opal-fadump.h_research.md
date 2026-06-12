# Research: sources/linux/arch/powerpc/platforms/powernv/opal-fadump.h

## Purpose
This header defines the PowerNV/OPAL-specific metadata and CPU-register decoding structures used by fadump and OPAL core export code. It is the shared schema for interpreting firmware-preserved dump metadata.

## Important APIs/Data Structures
- `OPAL_FADUMP_MIN_BOOT_MEM`: minimum boot memory size constraint to keep firmware-loaded kernel/initrd away from preserved crash memory.
- `OPAL_FADUMP_VERSION`: version tag for kernel metadata layout.
- `struct opal_fadump_mem_struct`: kernel metadata passed to firmware, including region counts, registered region counts, fadump header address, and an array of `opal_mpipl_region`.
- CPU-state format helpers:
  - `struct hdat_fadump_thread_hdr`
  - `struct hdat_fadump_reg_entry`
  - register type and ID constants such as `HDAT_FADUMP_REG_TYPE_GPR`, `HDAT_FADUMP_REG_ID_NIP`, and `HDAT_FADUMP_REG_ID_MSR`
- Inline decoding helpers:
  - `opal_fadump_set_regval_regnum()`
  - `opal_fadump_read_regs()`

## Control Flow
- The header itself has no runtime entrypoint, but its inline helpers define the core decode path:
  - `opal_fadump_read_regs()` clears a `pt_regs` instance, iterates firmware register entries, optionally endian-swaps values, and dispatches each entry to `opal_fadump_set_regval_regnum()`.
  - `opal_fadump_set_regval_regnum()` maps either GPR indices or selected SPR/architected pseudo-register IDs into the correct `pt_regs` field.

## Dependencies
- PowerPC register numbering from `<asm/reg.h>`.
- Fadump/MPIPL region definitions supplied by the broader PowerPC crash-dump headers included transitively by users.
- Users expect `struct pt_regs` layout semantics.

## Integration Points
- Included by both `opal-fadump.c` and `opal-core.c`.
- Acts as the data-contract boundary between firmware CPU-state blobs and Linux `pt_regs`-based ELF note generation.

## Risks
- Only a subset of SPRs and pseudo-register IDs are decoded; unsupported entries are silently ignored.
- Version comments assume backward-compatible firmware evolution, but callers still need to validate metadata versions.
- Endianness handling is caller-controlled via the `cpu_endian` argument, so misuse would corrupt register reconstruction.

## Test/Build Signals
- Header-only functionality is validated indirectly through callers compiling and successfully reconstructing CPU notes.
- No separate build artifact exists.
- Runtime evidence is correct register state appearing in fadump or OPAL core ELF notes.

