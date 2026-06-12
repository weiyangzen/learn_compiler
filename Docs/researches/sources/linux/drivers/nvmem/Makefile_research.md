# Research: sources/linux/drivers/nvmem/Makefile

## Purpose
This Makefile maps NVMEM Kconfig symbols to built-in or modular objects for the NVMEM core, layout bus, layout subdirectory, and provider drivers.

## Important APIs/data structures
The file uses kernel build variables such as `obj-$(CONFIG_NVMEM)`, composite object lists like `nvmem_core-y := core.o`, and per-module aliases such as `nvmem-imx-ocotp-y := imx-ocotp.o`. It also always descends into `layouts/`.

## Control flow
During kbuild evaluation, enabled symbols append their object names to `obj-y` or `obj-m`. Composite object variables define which source files are linked into each module. Some modules include conditional subobjects, such as `nvmem_stm32_romem-$(CONFIG_NVMEM_STM32_BSEC_OPTEE_TA)`.

## Dependencies
The Makefile depends on symbols declared in `drivers/nvmem/Kconfig` and `drivers/nvmem/layouts/Kconfig`. It also depends on the source files named in the object rules and kbuild support for composite modules.

## Integration points
It integrates Kconfig selection with the actual compilation units. `nvmem_core.o` builds `core.c`, `nvmem_layouts.o` builds `layouts.c`, and provider-specific modules build the platform drivers that call `devm_nvmem_register()`.

## Risks
Object name mismatches silently break module builds for a symbol. Inconsistent module names versus Kconfig help text can confuse users. Always descending into `layouts/` is expected, but individual layout objects still depend on their own symbols.

## Test/build signals
Build signals include `make drivers/nvmem/` compiling only selected objects, `modinfo` module names matching expectations, and no missing-object errors when toggling each listed Kconfig symbol.
