# Research: sources/linux/drivers/clk/clk-milbeaut.c

## Purpose
Implements the Socionext Milbeaut M10V clock controller. It combines bootloader-fixed PLL roots, fixed factors, custom write-enable muxes, custom dividers with optional write-valid handshakes, and a onecell provider split between early boot registration and later platform probing.

## Important APIs/data structures
- `struct m10v_clk_div_factors`, `struct m10v_clk_div_fixed_data`, and `struct m10v_clk_mux_factors`: declarative descriptions of the clock tree.
- `struct m10v_clk_divider`: custom divider object adding write-valid register support.
- Static tables:
  PLL/fixed-factor tables, divider tables, mux tables, and multiple `clk_div_table` mappings.
- Custom ops:
  `m10v_mux_ops` and `m10v_clk_divider_ops`.
- Global provider storage:
  `m10v_clk_data` and spinlock `m10v_crglock`.

## Control flow
- `m10v_cc_init()` runs early from DT.
  It allocates the onecell array, maps MMIO, resolves the external parent name, initializes all slots to `-EPROBE_DEFER`, registers the bootloader-fixed PLL/fixed-factor clocks, registers `rclk`, and publishes the provider.
- `m10v_clk_probe()` later maps the resource again, resolves the parent name, registers all remaining described dividers/fixed factors/muxes into the preallocated `m10v_clk_data`, and validates that each logical output slot is no longer an error pointer.
- Custom mux programming writes both the selected value and a per-field write-enable bit into the register.
- Custom divider programming computes the encoded divisor, writes it with a write-enable bit, and for certain register banks triggers a `DCHREQ` handshake plus `readl_poll_timeout()` wait for stabilization.
- Read-only dividers use `divider_ro_determine_rate()`, while writable ones use standard divider helper logic.

## Dependencies
- Common clock framework.
- MMIO access plus `readl_poll_timeout()`.
- DT early clock-provider hooks and a built-in platform driver.

## Integration points
- The early provider allows a subset of clocks to be referenced before full probe while all other slots intentionally defer.
- The later platform driver fills the deferred entries in place.
- Parent relationships are a mix of external root, bootloader-fixed PLLs, derived fixed factors, custom dividers, and custom muxes.

## Risks
- Global `m10v_clk_data` state means early init and later probe must happen in the expected order and for only one active instance.
- Custom write-enable semantics are nonstandard and encoded manually in both mux and divider paths.
- Some register banks require the extra `CLKSEL(11)` validation handshake; missing that on future clocks would create silent instability.
- The file contains visible duplicated lines in the extracted source, so edits should be reviewed carefully for accidental corruption.

## Test/build signals
- Uses both `CLK_OF_DECLARE_DRIVER` and `builtin_platform_driver`, indicating staged boot integration.
- No dedicated tests are present; design confidence comes from the declarative clock tables and explicit stabilization polling for fragile dividers.
