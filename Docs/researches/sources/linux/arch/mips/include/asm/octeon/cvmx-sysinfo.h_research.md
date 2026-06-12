# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-sysinfo.h

## Purpose
`cvmx-sysinfo.h` defines the bootloader-populated runtime system description used by Octeon executive and kernel-adjacent code to discover clocks, memory layout, board identity, and application core allocation.

## Important APIs/data structures
- `struct cvmx_sysinfo` is the central data structure. Key fields include:
  - System memory descriptors: `system_dram_size`, `phy_mem_desc_addr`.
  - Process memory layout: `stack_top`, `heap_base`, `stack_size`, `heap_size`.
  - CPU/application placement: `core_mask`, `init_core`, `exception_base_addr`.
  - Clocking: `cpu_clock_hz`, `dram_data_rate_hz`, `dfa_ref_clock_hz`.
  - Board identity and I/O addresses: `board_type`, revs, MAC base/count, serial, compact-flash base addresses, LED display base.
  - Bootloader config and console UART selection.
- `cvmx_sysinfo_get()` returns the current populated instance.

## Control flow
- The header contains no initialization logic; it documents the data contract that other code reads after a bootloader or minimal-initialization path populates it.
- Downstream helpers like `CVMX_WAIT_FOR_FIELD64` in `cvmx.h` depend on `cvmx_sysinfo_get()->cpu_clock_hz` for timeouts.

## Dependencies
- Includes `cvmx-coremask.h` for the `core_mask` field.
- Relies on fixed-width integer types.

## Integration points
- Widely consumed by CVMX helpers, boot memory setup, board support code, and timing/delay logic.
- Bridges bootloader metadata into both executive-style code and Linux integration layers.

## Risks
- The structure is intentionally unversioned for "private" executive use, so ABI drift across producers/consumers is a real maintenance risk.
- Some physical addresses require the caller to choose the proper virtual segment mapping; the header explicitly does not do that translation.
- Deprecated `init_core` remains present and can tempt new code away from `cvmx_coremask_first_core()`.

## Test/build signals
- Header-only data contract; practical validation comes from bootloader population and runtime consumers.
- No boot-time validation or kernel build was run in this task.
