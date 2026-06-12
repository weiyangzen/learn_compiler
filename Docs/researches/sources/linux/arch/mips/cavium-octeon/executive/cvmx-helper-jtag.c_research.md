# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-jtag.c

## Purpose
Implements the low-level QLM JTAG programming primitives used by errata workarounds and any code that must manipulate Octeon lane configuration through the internal CIU JTAG path.

## Important APIs/Data Structures
- `cvmx_helper_qlm_jtag_init()`: configures `CVMX_CIU_QLM_JTGC` clock divider, bypass mask, and mux selection.
- `cvmx_helper_qlm_jtag_shift(int qlm, int bits, uint32_t data)`: shifts up to 32 bits into the JTAG ring and returns shifted-out bits.
- `cvmx_helper_qlm_jtag_shift_zeros(int qlm, int bits)`: convenience wrapper for long zero runs.
- `cvmx_helper_qlm_jtag_update(int qlm)`: commits the 1072-bit staged chain to the targeted QLM.

## Control Flow
Initialization computes a JTAG clock divider from `cpu_clock_hz` and writes a model-specific bypass mask. Shift operations package `bits`, `data`, and QLM select bits into `CVMX_CIU_QLM_JTGD`, then poll the same CSR until the hardware clears the `shift` or `update` bit. Zero shifting repeatedly invokes the 32-bit primitive until the requested count is exhausted.

## Dependencies
Uses `cvmx_sysinfo_get()->cpu_clock_hz`, CIU JTAG register definitions, and model tests such as CN52XX and CN56XX pass 1.x handling.

## Integration Points
The errata helper calls into this file, but the exported routines are general-purpose enough for any future low-level QLM programming path. The code sits below the Ethernet helper layer and directly touches CIU programming registers.

## Risks
The file itself warns that incorrect JTAG programming can damage the chip. There are no safety interlocks beyond model-specific select/bypass quirks. Callers must know the exact chain bit layout and update timing.

## Test/Build Signals
The main runtime signal is forward progress of the poll loops on `CVMX_CIU_QLM_JTGD`; hangs imply hardware refusal to shift or update. There are no explicit error returns, so callers infer success from subsequent hardware behavior.
