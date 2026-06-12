# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-ciu3-defs.h

## Purpose
This header defines the CIU3 interrupt controller CSR map and selected bitfield layouts for newer Octeon families. It covers interrupt destinations, interrupt descriptor table entries, interrupt-source control/state, ECC controls, NMI, and timers.

## Important APIs/Data Structures
- Address macros include `CVMX_CIU3_DESTX_*`, `CVMX_CIU3_IDTX_*`, `CVMX_CIU3_ISCX_*`, `CVMX_CIU3_SISCX`, `CVMX_CIU3_TIMX`, and global control/status CSRs.
- Unions such as `cvmx_ciu3_ctl`, `cvmx_ciu3_destx_pp_int`, `cvmx_ciu3_idtx_ctl`, `cvmx_ciu3_intr_ram_ecc_st`, `cvmx_ciu3_intr_ready`, `cvmx_ciu3_iscx_ctl`, and `cvmx_ciu3_timx` provide typed access to register fields.
- `cvmx_ciu3_const` exposes block capabilities like destination and IDT counts.

## Control Flow
The file has no executable logic beyond address macros. Operational control flow is interrupt-controller driven: configure IDT entries, connect them to PP or IO destinations, enable or clear interrupt-source bits, then monitor readiness and ECC state.

## Dependencies
- Requires `CVMX_ADD_IO_SEG(...)`.
- Endian-specific struct layouts depend on `__BIG_ENDIAN_BITFIELD`.
- Assumes consumers know valid ranges for the very large `ISCX_*` address space and the smaller destination/timer windows.

## Integration Points
- Platform interrupt setup code maps sources to cores or IO destinations through `IDTX_*` and `DESTX_*`.
- Reliability/ECC handling uses `INTR_RAM_ECC_CTL` and `INTR_RAM_ECC_ST`.
- Slowdown, ready, and global stop registers integrate with low-level interrupt fabric bring-up.
- Timer-driven interrupts use `TIMX`.

## Risks
- `ISCX_*` macros expose a massive indexed space; off-by-one or stale source IDs can program the wrong interrupt line.
- The destination and source tables are cross-linked logically, but the header does not enforce consistency.
- Model-specific consumers must respect CIU3 semantics rather than reusing assumptions from CIU/CIU2.

## Test/Build Signals
- Build-time confidence comes from successful interrupt-subsystem compilation.
- Runtime signals include correct source-to-destination routing, write-one-set/write-one-clear behavior, timer interrupts, and ECC error reporting.
