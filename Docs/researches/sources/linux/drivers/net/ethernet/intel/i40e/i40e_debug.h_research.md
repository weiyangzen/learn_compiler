# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_debug.h

## Purpose
`i40e_debug.h` centralizes debug mask definitions and lightweight hardware-scoped logging macros for i40e. It lets code gate informational debug output on `hw->debug_mask` while using the device associated with a hardware structure for kernel logging.

## Important APIs and Data Structures
- `enum i40e_debug_mask` defines bit masks for subsystem logging: init, release, link, PHY, HMC, NVM, LAN, flow, DCB, diagnostics, Flow Director, package, iWARP, AdminQ subcategories, user, and all.
- `struct i40e_hw` is forward-declared.
- `i40e_hw_to_dev(struct i40e_hw *hw)` is declared as the bridge from hardware state to `struct device`.
- `hw_dbg` and `hw_warn` wrap `dev_dbg` and `dev_warn`.
- `i40e_debug(h, m, s, ...)` emits `dev_info` when the requested mask intersects the hardware debug mask.

## Control Flow
- There is no function control flow in this header.
- The `i40e_debug` macro performs a mask check before logging, so callers can leave detailed debug strings in normal execution paths without always emitting them.

## Dependencies
- Includes `<linux/dev_printk.h>` for device logging APIs.
- Depends on an implementation of `i40e_hw_to_dev` elsewhere in the driver.
- Assumes the `h` argument to `i40e_debug` has a `debug_mask` member.

## Integration Points
- Used by DCB, diagnostics, NVM, AdminQ, package, and other i40e code paths to gate logging by subsystem.
- `i40e_diag.c` uses `I40E_DEBUG_DIAG` for register-test failures.
- `i40e_dcb.c` uses `I40E_DEBUG_DCB` for invalid DCB hardware programming inputs and packet-buffer calculation failures.

## Risks
- The `i40e_debug` macro checks parameter `h` but calls `i40e_hw_to_dev(hw)` instead of `i40e_hw_to_dev(h)`. This requires a local variable named `hw` in callers and is fragile if used with a differently named expression.
- Because `i40e_debug` emits at `dev_info`, enabling masks can produce high-volume informational logs in paths that may run repeatedly.
- Debug mask values are ABI-like for developer workflows; changing values can break existing debug scripts or expectations.

## Test/Build Signals
- Build failures will expose macro use in scopes that lack a local `hw` symbol.
- Runtime validation is straightforward: set `hw->debug_mask` bits and confirm expected subsystem messages appear while unrelated masks stay quiet.
- Static review should check new `i40e_debug` call sites for local `hw` naming and format-string correctness.
