# Research: sources/linux/arch/powerpc/platforms/powernv/opal-core.c

## Purpose
This file exports an OPAL firmware core dump as an ELF-format binary under sysfs after an MPIPL/fadump-style reboot. It reconstructs PT_NOTE and PT_LOAD segments from OPAL metadata and CPU state data so userspace tools can inspect OPAL firmware memory.

## Important APIs/Data Structures
- `struct opalcore_config`: central configuration holding CPU metadata, PT_LOAD regions, ELF buffer state, and total exposed file size.
- `struct opalcore`: linked-list node describing one PT_LOAD-backed OPAL memory segment.
- `opalcore_config_init()`: discovers whether a previous boot left usable OPAL dump metadata.
- `create_opalcore()`: builds the ELF header, program headers, note segments, and PT_LOAD mapping list.
- `read_opalcore()`: sysfs binary-file reader for the synthetic ELF core.
- CPU note builders: `append_elf64_note()`, `fill_prstatus()`, `auxv_to_elf64_notes()`, and `opalcore_append_cpu_notes()`.
- Cleanup/control: `opalcore_cleanup()` and `release_core_store()`.

## Control Flow
- `opalcore_init()` runs at `fs_initcall` time:
  - Calls `opalcore_config_init()` to inspect `/ibm,opal/dump`, `mpipl-boot`, and OPAL MPIPL tags.
  - If metadata is valid, calls `create_opalcore()`.
  - Publishes the resulting binary as `sysfs` file `core` under `/sys/firmware/opal/mpipl/`, plus a compatibility symlink at the old location.
- `opalcore_config_init()`:
  - Verifies dump compatibility.
  - Reads OPAL and CPU metadata tags through `opal_mpipl_query_tag()`.
  - Allocates `oc_conf`.
  - Extracts PT_LOAD regions from OPAL metadata.
  - Validates CPU state data size/version and computes CPU count.
- `create_opalcore()`:
  - Allocates a page-aligned buffer for ELF headers and notes.
  - Reads OPAL base and boot entry from the `ibm,opal` node.
  - Emits one PT_NOTE header plus one PT_LOAD per exported OPAL memory region.
  - Builds a linked list describing how later reads map file offsets onto preserved physical memory.
  - Appends per-CPU `NT_PRSTATUS` notes and an `NT_AUXV` note.
- `read_opalcore()` first copies the synthetic ELF header/note buffer, then walks `opalcore_list` and memcpy's the preserved firmware memory into the read buffer.
- `release_core_store()` allows userspace to free the sysfs-exported core structures by writing `1`.

## Dependencies
- OPAL MPIPL/fadump metadata definitions, ELF core helpers, sysfs/bin-attribute infrastructure, and device-tree access.
- Register decoding helpers from `opal-fadump.h`.
- Preserved firmware memory must still be addressable through `__va()`.

## Integration Points
- Closely tied to OPAL fadump/MPIPL conventions and tags.
- Exports data to userspace through `/sys/firmware/opal/mpipl/core` and a compatibility symlink.
- Shares crash-origin signaling via global `kernel_initiated`, which affects the synthetic signal value for the crashing CPU.

## Risks
- The file trusts preserved metadata and memory layout from firmware; version mismatches are warned about but still processed.
- It assumes preserved physical memory can be safely accessed through direct mappings.
- Releasing the exported core invalidates subsequent access, so userspace ordering matters.

## Test/Build Signals
- Built only when `CONFIG_OPAL_CORE` selects `opal-core.o`.
- Initialized via `fs_initcall(opalcore_init)`.
- Runtime signals are creation of the `mpipl` kobject, the `core` bin attribute, and successful readout of ELF-formatted data after an MPIPL boot.
