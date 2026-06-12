# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pch_refclk.c

## Purpose
This file programs and reads PCH reference clocks for IBX/CPT/LPT platforms, including LPT iCLKIP, CLKOUT_DP, spread-spectrum clocking, and FDI mPHY programming.

## Important APIs/Data Structures
Public APIs are `lpt_program_iclkip()`, `lpt_disable_iclkip()`, `lpt_get_iclkip()`, `lpt_iclkip()`, `intel_init_pch_refclk()`, and `lpt_disable_clkout_dp()`. Internal structures include `struct iclkip_params` for virtual root frequency, divisor, phase increment, aux divisor, and derived frequency.

## Control Flow
LPT iCLKIP computation derives divider/phase settings for the requested adjusted mode clock, disables iCLKIP, writes SBI ICLK registers under lock, waits for initialization, and ungates pixel clock. LPT CLKOUT_DP enable/disable sequences manipulate SSC controls and optional FDI mPHY programming. Initialization checks active SPLL/WRPLL dependencies on PCH SSC before disabling it; otherwise it enables CLKOUT_DP for FDI analog encoders or disables it. IBX/CPT initialization inspects panel/LVDS/eDP presence, CK505 availability, SSC use by active DPLLs, computes the final DREF state, and sequences source/output enable/disable with delays.

## Dependencies
The file depends on Intel SBI access and registers, PCH display type macros, display register access, panel SSC policy, encoder enumeration, DPLL state/registers, and platform flags.

## Integration Points
PCH display enable uses LPT iCLKIP helpers, PCH detection selects whether refclk initialization runs, and panel SSC settings influence DREF programming. Runtime suspend/resume and DPLL ownership are affected by whether PCH SSC remains enabled.

## Risks
Reference clock programming is highly sequence- and delay-sensitive. Disabling PCH SSC while active PLLs use it can break display output. LPT LP lacks FDI, so FDI requests must be suppressed. iCLKIP calculations WARN when exact requested frequency cannot be represented.

## Test/Build Signals
Runtime logs include iCLKIP setting debug messages, FDI mPHY reset timeout errors, SPLL/WRPLL using PCH SSC logs, and DREF panel/SSC logs. Tests should include LPT-H analog FDI, LPT-LP, CPU eDP with SSC, LVDS, and active BIOS-inherited PLLs.
