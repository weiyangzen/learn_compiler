# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mux.h

## Purpose
This header defines mux metadata, predivider descriptors, mux clock macros, and the notifier payload used by SUNXI CCU parent-selection logic.

## Important APIs/Data Structures
- `struct ccu_mux_fixed_prediv` and `struct ccu_mux_var_prediv` describe parent-specific predivision rules.
- `struct ccu_mux_internal` holds mux bitfields, optional translation table, and predivider arrays.
- `struct ccu_mux` combines `enable`, mux metadata, and `struct ccu_common`.
- Macro families declare mux clocks with string, firmware-name, `clk_hw`, or parent-data initialization.
- `struct ccu_mux_nb` carries notifier state, including `delay_us`, `bypass_index`, and `original_index`.

## Control Flow
- No executable flow here, but the structure fields directly drive predivider calculation and notifier behavior in `ccu_mux.c`.
- Macro choice governs whether gate semantics and closest-rate behavior are attached.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`.

## Integration Points
- Included by mux-enabled CCU helpers and many SoC-specific CCU source files.
- Provides the contract for `ccu_mux_helper_*` and notifier registration.

## Risks
- Table-based mux translation and parent-specific predivider arrays are easy to initialize incorrectly because the relationships are implicit.
- Notifier payload fields must match the actual hardware tree, especially `bypass_index`.

## Test/Build Signals
- Build signal is successful macro expansion and helper linkage.
- Runtime signal is correct mux behavior and notifier-driven temporary reparenting.
