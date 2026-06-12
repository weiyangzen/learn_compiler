# Research: sources/linux/arch/mips/txx9/generic/setup.c

## Purpose
Handles platform setup for `sources/linux/arch/mips/txx9/generic/setup.c`, including machine identification, memory or device registration, and wiring generic MIPS hooks into board-specific behavior.

## Important APIs/Data Structures
- struct txx9_iocled_data
- struct txx9_sramc_dev
- function `txx9_reg_res_init()` calling `ARRAY_SIZE, sprintf, request_resource`
- function `find_board_byname()` calling `ARRAY_SIZE, strstr`
- function `prom_init_cmdline()` calling `strcat, strchr`
- function `early_flush_dcache()` calling `read_c0_config, cache_op`
- function `txx9_cache_fixup()` calling `read_c0_config, write_c0_config, early_flush_dcache`
- function `txx9_cache_fixup()`
- function `preprocess_cmdline()` calling `strscpy, strsep, strncmp`
- function `select_board()` calling `preprocess_cmdline, prom_getenv, find_board_byname`

## Control Flow
- Top-level execution visible in this file follows the function order: `txx9_reg_res_init()` -> `ARRAY_SIZE, sprintf, request_resource`; `find_board_byname()` -> `ARRAY_SIZE, strstr`; `prom_init_cmdline()` -> `strcat, strchr`; `early_flush_dcache()` -> `read_c0_config, cache_op`; `txx9_cache_fixup()` -> `read_c0_config, write_c0_config, early_flush_dcache, pr_info`; `txx9_cache_fixup()`; `preprocess_cmdline()` -> `strscpy, strsep, strncmp, find_board_byname`.
- Registration hooks connect the file into boot/runtime via `arch_initcall(_txx9_arch_init)`; `device_initcall(_txx9_device_init)`.
- Interrupt dispatch terminates in `plat_irq_dispatch`, so masking, pending-bit decoding, and CPU IRQ routing in this file are on the hot path for every delivered platform interrupt.
- Time setup enters through `plat_time_init`, which is the architecture hook generic boot code expects to initialize clocks before scheduling and timer services fully start.

## Dependencies
- Included headers: `linux/init.h`, `linux/kernel.h`, `linux/types.h`, `linux/interrupt.h`, `linux/string.h`, `linux/export.h`, `linux/clk-provider.h`, `linux/clkdev.h`, `linux/err.h`, `linux/gpio/driver.h`.
- Subsystem dependencies are visible through calls such as `platform_device_register_simple`, `ioremap`, `platform_device_alloc`, `clk_hw_register_fixed_rate`, `clk_hw_register_fixed_factor`, `clk_hw_register_clkdev`, `device_register`.

## Integration Points
- Kernel hook: `arch_initcall(_txx9_arch_init)`.
- Kernel hook: `device_initcall(_txx9_device_init)`.
- Exports symbol `__swizzle_addr_b` to other objects or modules.
- Publishes platform devices for later driver binding.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.
- Failure handling is coarse-grained in places, often escalating directly to restart, panic, or permanent halt rather than staged recovery.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
