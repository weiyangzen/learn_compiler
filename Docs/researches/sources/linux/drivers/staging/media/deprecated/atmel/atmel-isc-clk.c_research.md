# Research: sources/linux/drivers/staging/media/deprecated/atmel/atmel-isc-clk.c

## Purpose
`atmel-isc-clk.c` implements the common clock-provider support used by deprecated Atmel/Microchip ISC drivers. It registers ISC-generated clocks, programs parent/divider selections through controller registers, and coordinates runtime PM while clocks are prepared or queried.

## Important APIs/data structures
- Exported `atmel_isc_clk_init()` registers all supported ISC clocks for an `isc_device`.
- Exported `atmel_isc_clk_cleanup()` unregisters clocks and removes the OF clock provider.
- `struct isc_clk` stores `clk_hw`, backing clock pointer, regmap, lock, ID, parent ID, divider, and device.
- `isc_clk_ops` implements prepare/unprepare, enable/disable, is_enabled, recalc_rate, determine_rate, set/get parent, and set_rate.

## Control flow
Clock initialization marks each stored clock as invalid, then registers `ISC_ISPCK` if required and `ISC_MCK` unconditionally. Registration reads parent clocks from the device tree, limits ISPCK parent count where needed, creates a `clk_hw`, and adds an OF provider for MCK. Prepare resumes the device and waits for the clock status-in-progress bit to clear. Enable writes divider and parent fields in `ISC_CLKCFG`, sets `ISC_CLKEN`, and verifies `ISC_CLKSR`. Rate determination searches parents and divisors up to `ISC_CLK_MAX_DIV + 1` for the closest rate. Cleanup removes the OF provider and unregisters any valid clocks.

## Dependencies
The file depends on common clock framework, clkdev/provider APIs, PM runtime, regmap, and local ISC register definitions. The parent clocks and optional `clock-output-names` come from device tree.

## Integration points
SAMA5D2 and SAMA7G5 probe paths call `atmel_isc_clk_init()` after hclock enable and call cleanup on remove/error paths. The SAMA5D2 wrapper uses the registered ISPCK for controller operation; SAMA7G5 does not require ISPCK.

## Risks
Runtime PM imbalance in prepare/unprepare or is_enabled would affect the whole controller. `ISC_CLKCFG_SEL_MASK(n)` uses a computed range and must match hardware layout. Clock registration assumes one to three parents; unexpected device-tree parent counts fail probe. Error paths that call cleanup after partial registration rely on `ERR_PTR(-EINVAL)` initialization.

## Test/build signals
Build requires common clock and regmap support. Runtime signals include successful clock registration, valid OF clock provider for MCK, `clk_set_rate()` choosing expected dividers, no `-ETIMEDOUT` from `isc_wait_clk_stable()`, and balanced PM usage during clock operations.
