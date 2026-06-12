# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-ciu-defs.h

## Purpose
This header defines the original CIU interrupt-control register map for Octeon systems. It covers interrupt summaries and enables, mailbox and poke address helpers, watchdog and timer CSRs, reset controls, and QLM/JTAG-related register layouts.

## Important APIs/Data Structures
- `CVMX_CIU_ADDR(...)` is the base addressing macro used by the rest of the file.
- CSR macros cover interrupt summaries/enables, reset controls, QLM registers, timers, and multicast timer controls.
- Inline helpers `CVMX_CIU_MBOX_CLRX`, `CVMX_CIU_MBOX_SETX`, `CVMX_CIU_PP_POKEX`, and `CVMX_CIU_WDOGX` compute model-specific addresses.
- Unions `cvmx_ciu_qlm`, `cvmx_ciu_qlm_jtgc`, `cvmx_ciu_qlm_jtgd`, `cvmx_ciu_soft_prst`, `cvmx_ciu_timx`, and `cvmx_ciu_wdogx` model selected CSRs.

## Control Flow
Most of the file is declarative, but the inline address helpers branch on `cvmx_get_octeon_family()` and specific family constants to return different mailbox, poke, or watchdog addresses. That family dispatch is the main behavioral logic embedded here.

## Dependencies
- Includes `<asm/bitfield.h>` for `__BITFIELD_FIELD(...)`.
- Depends on `CVMX_ADD_IO_SEG`, `cvmx_get_octeon_family()`, and `OCTEON_*` family constants from other Octeon headers.
- Uses masked `coreid` arithmetic to map per-core CSRs.

## Integration Points
- Interrupt controller code programs `INTX_EN*`, reads `INTX_SUM*`, and manipulates mailbox registers.
- Cross-core signaling integrates through `PP_POKEX` and mailbox set/clear helpers.
- Timer and watchdog management use `TIMX` and `WDOGX`.
- Board or SERDES setup code can consume the QLM/JTAG unions.

## Risks
- Address helpers are family-sensitive; using the wrong helper on a newer family yields valid-looking but wrong CSR addresses.
- Some address paths subtract large constants for newer parts, so ad hoc reimplementation is error-prone.
- The queue/core layout assumptions are encoded only in masks and offsets, with no runtime validation.

## Test/Build Signals
- Build signal is successful inclusion in interrupt-controller and platform code.
- Runtime validation includes watchdog countdown behavior, mailbox interrupt delivery, timer programming, and correct CSR addresses on each supported family.
