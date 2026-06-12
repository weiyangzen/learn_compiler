# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_cpu_pll_regs.h

## Purpose
This auto-generated header defines the MMIO register map for the Gaudi `PSOC_CPU_PLL` block. It gives firmware or kernel code symbolic access to the CPU PLL's divider, lock, reset, gating, relaxation, and frequency-check controls.

## Important APIs/Data Structures
The file exports only address macros.

Important register groups:
- Core PLL parameters: `mmPSOC_CPU_PLL_NR`, `NF`, `OD`, `NB`, and `CFG`.
- Lock and reset handling: `LOSE_MASK`, `LOCK_INTR`, `LOCK_BYPASS`, `DATA_CHNG`, `RST`, and `SLIP_WD_CNTR`.
- Divider programming: `DIV_FACTOR_*`, `DIV_FACTOR_CMD_*`, `DIV_SEL_*`, `DIV_EN_*`, and `DIV_FACTOR_BUSY_*`.
- Clock distribution and relaxation: `CLK_GATER`, `CLK_RLX_*`, `RLX_BITMAP_CFG`, and `RLX_BITMAP_*`.
- Frequency validation: `REF_CNTR_PERIOD`, `REF_LOW_THRESHOLD`, `REF_HIGH_THRESHOLD`, `PLL_NOT_STABLE`, and `FREQ_CALC_EN`.

There are no structs or bit masks here, so register field interpretation must come from another header or external documentation.

## Control Flow
There is no C control flow in the header. The implied programming sequence is:
1. Program base PLL factors and configuration.
2. Apply divider factors and issue associated divider commands.
3. Poll divider busy registers and lock/stability indicators.
4. Gate or relax downstream clocks after stable lock is reached.
5. Optionally enable frequency calculation and compare against thresholds.

This sequence is inferred from the register names.

## Dependencies
- Preprocessor support for macro expansion.
- MMIO helpers capable of reading and writing the listed addresses.
- Companion knowledge for field encodings, because this file provides no masks or helper macros.

The header has no include dependencies and no direct coupling to other source files in this work item.

## Integration Points
Probable consumers are:
- PSOC or early boot code that brings up CPU clocks.
- Power-management or clock-management paths that gate or relax clocks.
- Diagnostics that check lock interrupts, slip watchdog state, or calculated reference thresholds.

Those integration points are inferred from register naming and file placement.

## Risks
- PLL programming is order-sensitive; this header does not encode any safe sequence.
- Divider and lock state are split across multiple indexed registers, which increases the chance of partial updates.
- Because the file lacks masks, callers can easily write malformed bitfields if they combine raw values incorrectly.
- Misprogramming these addresses could destabilize CPU clocking rather than fail cleanly.

## Test/Build Signals
- Build signal: successful inclusion confirms the symbolic register namespace is available.
- Static signal: the register layout is coherent, with clear clustering around divider, gating, and stability features.
- Runtime signal: only hardware validation can confirm lock acquisition, divider propagation, and threshold behavior.
- There is no standalone unit-test target in this file.
