# Research: sources/linux/drivers/staging/sm750fb/ddk750_chip.c

## Purpose
`ddk750_chip.c` implements SM718/SM750/SM750LE chip identification, PLL calculation/formatting, core clock programming, memory size detection, and early hardware initialization for the SM750 framebuffer driver.

## Important APIs/Data Structures
- Static `chip` stores the current `enum logical_chip_type`.
- `sm750_get_chip_type()` and `sm750_set_chip_type()` read and set the logical chip type from PCI device/revision IDs.
- `get_mxclk_freq()` derives the main clock from `MXCLK_PLL_CTRL`, except SM750LE returns a fixed 130 MHz.
- `set_chip_clock()`, `set_memory_clock()`, and `set_master_clock()` program MXCLK, memory, and master-clock divisors.
- `ddk750_get_vm_size()` determines framebuffer memory size from chip type and `MISC_CTRL_LOCALMEM_SIZE`.
- `ddk750_init_hw()` applies power mode, gates, VGA configuration, clocks, memory reset, and optional engine shutdown.
- `sm750_calc_pll_value()` searches PLL M/N/OD/POD combinations closest to a requested clock.
- `sm750_format_pll_reg()` converts a `struct pll_value` into a PLL control register value.

## Control Flow
Chip type is set once from device identification. Hardware initialization forces power mode 0, enables display/local memory gates, sets graphics mode, programs requested chip/memory/master clocks, optionally resets local memory, and optionally disables 2D/overlay/video-alpha/alpha/DMA engines. Clock helpers avoid programming fixed-clock SM750LE. PLL calculation iterates N and divisor values, computes candidate M values, tracks minimum frequency error, and stores the best PLL fields.

## Dependencies
The file depends on `ddk750_reg.h` for register constants, `ddk750_chip.h` for public structures/enums and `peek32()`/`poke32()`, `ddk750_power.h` for gate/engine helpers, Linux `sizes.h`, and x86 port I/O for the SM750LE VGA configuration branch.

## Integration Points
Higher-level framebuffer initialization calls `sm750_set_chip_type()`, `ddk750_get_vm_size()`, and `ddk750_init_hw()`. Mode programming in `ddk750_mode.c` reuses `sm750_calc_pll_value()` and `sm750_format_pll_reg()`. Power gating uses `sm750_set_current_gate()` and engine helpers from `ddk750_power.c`.

## Risks
- Global chip state must be set before callers rely on chip-specific behavior.
- PLL math assumes clock ranges that avoid overflow and uses integer rounding; requested clocks may not be exact.
- SM750LE fixed-clock paths skip clock programming, so callers must not expect arbitrary clock requests on that chip.
- Memory-size detection for non-LE chips depends on GPIO/local-memory register state after enabling GPIO gate.

## Test/Build Signals
- Build should catch missing register macros and x86-only port-I/O guards.
- Hardware bring-up tests should verify chip type detection for SM718, SM750, SM750LE, and unknown IDs.
- Clock tests should compare requested vs. returned PLL frequencies across representative pixel/chip clocks.
- Initialization tests should confirm engine disable and memory reset bits are written when requested.
