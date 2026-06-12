# Research: sources/linux/arch/mips/include/asm/octeon/cvmx.h

## Purpose
`cvmx.h` is the core Octeon low-level utility header. It defines address-space helpers, physical/virtual conversions, generic 64-bit MMIO read/write wrappers, node-aware CSR access, timing/cycle helpers, and a few common utility macros used throughout the Octeon support stack.

## Important APIs/data structures
- Address-space helpers: `CVMX_ADD_SEG32`, `CVMX_ADD_SEG`, `CVMX_ADD_IO_SEG`, `cvmx_build_io_address()`, `cvmx_build_bits()`, and `cvmx_build_mask()`.
- Pointer translation: `cvmx_ptr_to_phys()` and `cvmx_phys_to_ptr()`.
- Generated load/store functions via `CVMX_BUILD_WRITE64` and `CVMX_BUILD_READ64`, plus wrappers `cvmx_write_csr()`, `cvmx_read_csr()`, `cvmx_write_io()`, `cvmx_send_single()`, and `cvmx_read_csr_async()`.
- CPU/topology/time helpers: `cvmx_get_proc_id()`, `cvmx_get_core_num()`, `cvmx_get_node_num()`, `cvmx_get_local_core_num()`, `cvmx_get_cycle()`, `cvmx_get_cycle_global()`, `cvmx_octeon_num_cores()`.
- Utility instructions: `cvmx_pop()`, `cvmx_dpop()`.
- Polling macro `CVMX_WAIT_FOR_FIELD64(...)` is a widely useful register-wait abstraction.

## Control flow
- `cvmx_write_csr()` adds an important ordering rule: writes into the RSL space force completion by reading `CVMX_MIO_BOOT_BIST_STAT`.
- `cvmx_ptr_to_phys()` branches on pointer size and segment to derive a hardware-consumable physical address.
- `cvmx_phys_to_ptr()` maps physical addresses back into XKPHYS or KSEG0 depending on ABI width.
- `cvmx_read_csr_async()` constructs an IOBDMA descriptor that targets local scratch memory.
- `CVMX_WAIT_FOR_FIELD64` loops until a CSR field matches a predicate or a cycle-derived timeout expires.

## Dependencies
- Includes Linux kernel basics and a broad swath of Octeon CSR headers plus bootinfo/bootmem/L2C helpers.
- Relies on assembly helpers from `cvmx-asm.h` and runtime board timing data from `cvmx_sysinfo_get()`.

## Integration points
- Nearly every other Octeon header in this subset assumes `cvmx.h` for MMIO, segment arithmetic, cache-line alignment, and core/node discovery.
- POW, SPI, SRIO, USB, and PCIe-related code all build on these primitives.

## Risks
- The pointer/physical translation helpers encode architecture assumptions; misuse outside the expected segments or ABI can generate bad device addresses.
- `cvmx_write_csr()` has side effects beyond a plain store because of the forced readback rule; callers must understand that it is not a cheap raw write.
- The polling macro depends on `cpu_clock_hz` from sysinfo; bogus clock data skews all timeouts.

## Test/build signals
- This is a foundational header, so compilation failures here would surface broadly.
- Functional validation normally comes indirectly through all higher-level Octeon subsystems; I did not run a build or runtime smoke test in this task.
