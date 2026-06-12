# Research: sources/linux/drivers/clk/Makefile

## Purpose
Builds the common clock framework core and dispatches into vendor subdirectories. It maps `CONFIG_*` symbols to generic framework objects, KUnit tests, standalone clock drivers, and per-vendor directories.

## Important APIs/Data Structures
- Kbuild variables: `obj-*`, composite lists like `clk-test-y` and `clk-fixed-rate-test-y`.
- Core framework objects: `clk.o`, `clk-divider.o`, `clk-fixed-factor.o`, `clk-gate.o`, `clk-mux.o`, `clk-composite.o`, `clk-fractional-divider.o`, `clk-gpio.o`.
- Directory fan-out: `obj-y += actions/`, `analogbits/`, `aspeed/`, `at91/`, etc.

## Control Flow
Kbuild evaluates config symbols and assembles object lists. When `CONFIG_COMMON_CLK` is set, core clock framework objects are compiled. Additional object files or directories are included based on individual driver symbols or architecture symbols. Some objects are only included under extra conditions such as `CONFIG_OF=y` or `CONFIG_KUNIT`.

## Dependencies
- Consumes Kconfig outputs such as `CONFIG_COMMON_CLK`, `CONFIG_COMMON_CLK_AT91`, `CONFIG_COMMON_CLK_ASPEED`, `CONFIG_CLK_ACTIONS`, and many more.
- Ties into device tree support with `ifeq ($(CONFIG_OF), y)` for `clk-conf.o`.
- Uses KUnit enablement for test helper objects and dtbo test assets.

## Integration Points
- Directly builds the listed subtrees: `actions/`, `analogbits/`, `aspeed/`, and conditionally `at91/`.
- Links generic clock-provider helpers used by vendor drivers in this work item.
- Encodes build ordering expectations, including sorted hardware and directory sections.

## Risks
- Wrong config symbol names or missing `obj-*` entries cause drivers to disappear from builds with little runtime visibility.
- Directory entries under unconditional `obj-y` can compile code even when feature symbols are off, so subtree Makefiles must remain self-guarded.
- KUnit dtbo object lists are easy to break if filenames drift from test sources.

## Test/Build Signals
- `make drivers/clk/` should reflect these object lists in the compile plan.
- KUnit-related signals include `CONFIG_CLK_KUNIT_TEST`, `CONFIG_CLK_FIXED_RATE_KUNIT_TEST`, and `CONFIG_CLK_GATE_KUNIT_TEST`.
- Build failures usually appear as missing objects, unresolved references, or bad directory symbol gating.
