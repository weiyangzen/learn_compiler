# Research: sources/linux/drivers/clk/mmp/clk.h

## Purpose
- Declares the shared data structures, flags, helper APIs, and descriptor formats used across the MMP-family clock and power-domain drivers.

## Important APIs/Data Structures
- Defines per-clock implementation structs such as `mmp_clk_factor`, `mmp_clk_mix`, and `mmp_clk_gate`.
- Defines descriptor structs for bulk registration: fixed-rate, fixed-factor, general gate, gate, mux, divider, and PLL entries.
- Declares `struct mmp_clk_unit`, provider helpers such as `mmp_clk_init()` and `mmp_clk_add()`, plus power-domain registration via `mmp_pm_domain_register()`.

## Control Flow
- This is an interface header, so the key “flow” is architectural: SoC-specific files populate descriptor arrays using these types and then call the shared registration helpers declared here.

## Dependencies
- Pulls in `clk-provider`, `math.h`, PM domain types, and `clkdev`.

## Integration Points
- Shared by all listed MMP clock, reset, and power-island source files.
- Encodes API contracts such as `DEFINE_MIX_REG_INFO()` and flag meanings like `MMP_CLK_GATE_NEED_DELAY` and `MMP_PM_DOMAIN_NO_DISABLE`.

## Risks
- The header exposes many loosely checked descriptor formats; misuse by SoC files can compile successfully but misprogram hardware.
- The “ID 0 means don’t store in onecell table” convention is implicit at the helper-layer call sites, not enforced here.

## Test/Build Signals
- Build signal: central compile-time dependency for the MMP clock subsystem.
- Integration signal: any incompatible change here fans out across nearly every MMP clock driver.
