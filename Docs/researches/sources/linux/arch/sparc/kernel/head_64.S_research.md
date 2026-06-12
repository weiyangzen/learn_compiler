# Research: sources/linux/arch/sparc/kernel/head_64.S

## Purpose
Implements the earliest SPARC64 boot sequence. It queries the PROM client interface, discovers platform compatibility and MMU handles, records boot mapping details, and requests a `KERNBASE` mapping for the kernel image.

## Important APIs/Data Structures
- Entry symbols `_start/start/stext` branch into `sparc64_boot`.
- Emits the boot header fields (`HdrS`, root/ramdisk data, `bootstr_info`, `reboot_command`).
- Defines embedded PROM service strings and storage such as `prom_root_node`, `prom_mmu_ihandle_cache`, `prom_boot_mapping_mode`, `is_sun4v`, and `sun4v_chip_type`.

## Control Flow
- Clear `PSTATE_AM` in case the boot loader left 32-bit address masking enabled.
- Use position-independent PROM CIF calls to discover the root node, chosen node, `"mmu"` handle, and physical translation of the currently executing PC.
- Store mapping mode and aligned physical base, then invoke PROM `"map"` to create a `KERNBASE` mapping covering the rounded-up kernel image.
- Subsequent code (outside the shown excerpt) uses the recorded data to switch execution into the final kernel mapping.

## Dependencies
- Depends on OpenBoot PROM client-interface calling conventions and SPARC64 privileged register semantics.
- Coupled to external boot loaders through the header format and expected load address range.

## Integration Points
- Establishes global PROM metadata later consumed throughout the SPARC64 platform code.
- Detects `sun4v` vs other hardware early enough for later boot and trap setup decisions.

## Risks
- The code is intentionally position-independent and stack-slot-sensitive; editing it casually can break PROM calls before the MMU transition.
- Mapping sizes are rounded to 4MB boundaries, so header and image-size assumptions matter.

## Test/Build Signals
- Build signal is successful early text placement and assembly.
- Runtime signals are successful PROM property retrieval, correct `KERNBASE` mapping, and continued boot on both sun4u and sun4v systems.
