# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.h

## Purpose

`ppatomctrl.h` defines the legacy AtomBIOS-facing PowerPlay control data structures and declares the helper API implemented by `ppatomctrl.c`. It is the type contract for clock divider outputs, voltage tables, memory timing tables, spread-spectrum metadata, AVFS fields, GPIO pin assignments, and leakage tables.

## Important APIs/Data Structures

- Clock divider structures:
  - `pp_atomctrl_clock_dividers`, `_rv730`, `_kong`, `_ci`, `_vi`, and `_ai`.
  - Feedback divider unions `pp_atomctrl_tcipll_fb_divider` and `pp_atomctrl_s_mpll_fb_divider`.
- Memory clock and timing structures:
  - `pp_atomctrl_memory_clock_param`, `pp_atomctrl_memory_clock_param_ai`.
  - `pp_atomctrl_mc_reg_table`, `pp_atomctrl_mc_reg_entry`, and `pp_atomctrl_mc_register_address`.
  - `pp_atomctrl_memory_clock_range_table`.
- Voltage/GPIO structures:
  - `pp_atomctrl_voltage_table` and `pp_atomctrl_voltage_table_entry`.
  - `pp_atomctrl_gpio_pin_assignment`.
- Spread spectrum:
  - `pp_atomctrl_spread_spectrum_mode`.
  - `pp_atomctrl_internal_ss_info`.
- ASIC profiling/leakage:
  - `pp_atom_ctrl__avfs_parameters`.
  - `AtomCtrl_HiLoLeakageOffsetTable`.
  - `AtomCtrl_EDCLeakgeTable`.
- Public function declarations cover MC table initialization, AtomBIOS clock divider computation, voltage table and EVV lookup, GPIO assignment, eFuse reads, spread spectrum, AVFS/SVI2/leakage, voltage range, and shared rail information.

## Control Flow

The header has no executable control flow. It organizes constants, types, typedefs, and `extern` function declarations. Fixed maximums such as `PP_ATOMCTRL_MAX_VOLTAGE_ENTRIES`, `VBIOS_MC_REGISTER_ARRAY_SIZE`, `VBIOS_MAX_AC_TIMING_ENTRIES`, and `MAX_SCLK_RANGE` establish array bounds used by `ppatomctrl.c`.

## Dependencies

- Includes `hwmgr.h`, which provides `struct pp_hwmgr` and PowerPlay hardware-manager context.
- Relies on Linux fixed-width types and AtomBIOS-compatible integer typedefs available through included headers.
- The declared API depends on AtomBIOS command/data table formats, although most AtomBIOS structure names are kept in the `.c` file.

## Integration Points

ASIC-specific PowerPlay code includes this header when it needs legacy AtomBIOS-derived parameters. The structs declared here are output buffers filled by `ppatomctrl.c` and then consumed by clock/voltage/memory programming code. The header also bridges old and newer ASIC families by exposing separate SI, VI, AI, Kong, and RV730-style parameter shapes.

## Risks

- Many structures mirror firmware layouts conceptually but are not explicitly packed here; they are mostly driver output containers, so callers should not assume they can be cast directly onto BIOS memory.
- Fixed-size arrays require implementation-side count validation. Some APIs do not expose an input capacity, so the implementation must enforce header constants.
- Several typedefs preserve historical naming and mixed style, increasing the chance of using the wrong divider or voltage table type for an ASIC generation.
- Function declarations do not document units consistently; most clock inputs/outputs are 10 kHz, while voltages and profiling coefficients use mixed units.

## Test/Build Signals

- Compilation of `ppatomctrl.c` is the primary check that definitions and prototypes remain aligned.
- Consumers should build against the correct output structure type for each ASIC generation.
- API tests should cover maximum entry counts for voltage, MC register, AC timing, and SCLK range arrays.
- Documentation or assertions around clock and voltage units would reduce integration errors in downstream hardware-manager code.
