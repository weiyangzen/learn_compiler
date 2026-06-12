# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-jtag.h

## Purpose
Declares the helper-layer JTAG primitives used to manipulate Octeon QLM state serially. It is a low-level interface for shifting control bits into the SerDes/JTAG path.

## Important APIs/Data Structures
- `cvmx_helper_qlm_jtag_init(void)` establishes JTAG access state.
- `cvmx_helper_qlm_jtag_shift(int qlm, int bits, uint32_t data)` shifts a value through the selected QLM JTAG chain and returns shifted-out data.
- `cvmx_helper_qlm_jtag_shift_zeros(int qlm, int bits)` is a convenience for clocking padding bits.
- `cvmx_helper_qlm_jtag_update(int qlm)` commits the shifted state.

## Control Flow
The API suggests a strict sequence: initialize JTAG access, shift one or more fields for a chosen QLM, optionally flush padding zeros to position the chain, then issue an update pulse so the new state takes effect. Because `shift` returns data, callers can also use the same path for read-modify-write sequences against QLM control fields.

## Dependencies
- Depends on fixed-width integer support through `uint32_t`.
- Depends on QLM numbering and an implementation that understands the underlying JTAG scan-chain topology.
- The helpers are intentionally low-level and assume the caller handles ordering, field widths, and any model-specific register map.

## Integration Points
- Used by QLM tuning, errata workarounds, and high-speed interface bring-up code.
- Complements the errata helper by exposing the primitive mechanism needed to reach SerDes configuration state.

## Risks
- JTAG-style serial programming is sensitive to bit order, shift length, and update timing; a one-bit mistake can target the wrong field while still completing successfully.
- These helpers likely run before normal link diagnostics are available, so failures can be difficult to observe directly.

## Test/Build Signals
- Build coverage is only that callers match the prototypes and types.
- Practical validation comes from successful QLM configuration and stable high-speed link training after JTAG-driven tuning steps.
